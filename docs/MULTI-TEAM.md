# Multiple teams on one platform

Several teams share these clusters. Team B must not see team A's applications, and must not be able to act on them. This describes how that is enforced, and what to do when it needs to change.

## The rule

**One ArgoCD AppProject per team.** The project is the boundary. Everything a team is allowed to do is written inside that team's project file, and ArgoCD evaluates a project role only against applications in that project.

Adding a team is therefore one new file in this repo — `scripts/add-team.sh` writes it — and never an edit to the platform's own configuration.

## Why the RBAC lives in the project, not in `policy.csv`

ArgoCD has a global `policy.csv` in its Helm values. Putting team grants there would work, but it is rendered once at bootstrap: every new team would mean editing the platform's own config and redeploying ArgoCD. Declaring the grant inside the AppProject (`spec.roles[].groups`) keeps team onboarding a reviewed PR against this repo.

The global policy is therefore deliberately small — it grants the platform team admin everywhere, and nothing else.

## What actually enforces the isolation

Three things, and all three are required:

1. **`policy.default: ""`** in the ArgoCD values. An authenticated user with no matching grant gets *nothing*. If anyone ever sets this to a default role, every team silently gains that role across every project, and the isolation below evaporates without an error anywhere.
2. **Project-scoped policies** — `p, proj:<team>:developer, applications, get, <team>/*, allow`. The `<team>/*` object pattern is what confines the grant to that project.
3. **Scoped destinations** — a project may only deploy into `<team>-*` namespaces. Without this, a team could deploy *into* another team's namespace even while unable to see their Application.

Verified on a live cluster: an identity holding team A's project role gets `PermissionDenied` when reading a different project's Application, and `argocd app list` returns nothing outside its own project.

## Roles as shipped

| Role | Granted to | Can |
|---|---|---|
| `platform-admin` (global) | `RELEASE_TEAM` | Everything, in every project. Operates the platform |
| `developer` (per project) | that team's GitHub team | See, sync, and read logs for **its own** applications |
| `viewer` (per project) | `READONLY_TEAM`, when set | See and read logs. No sync |

**Promotion is not in any team role.** Creating a Kargo `Promotion` requires the `promote` verb, granted per Kargo project to release managers only. A team can sync its own application in dev; moving it to staging stays a deliberate act by someone holding that verb. That separation is the point of the whole pipeline — keep it.

## Namespaces

A team's services live in namespaces prefixed with the team slug: `payments-checkout`, `payments-ledger`. The project's `destinations` allow `payments-*` and nothing else.

This is what makes adding a *service* free: no project edit, as long as the namespace carries the prefix. A service deployed outside the prefix is refused by ArgoCD — that refusal is the isolation working, not a bug to route around by widening the destination.

## Adding a team

```sh
cd platform-infra
./scripts/add-team.sh ../environment.env payments          # GitHub team defaults to the slug
./scripts/add-team.sh ../environment.env payments eng-payments   # or name it explicitly
```

It writes `argocd/projects/payments.yaml` and stops. Review, commit, PR. Then create the GitHub team if it does not exist, and onboard services per `platform-infra/docs/SERVICE-ONBOARDING.md`.

## The network layer

Authorization is only half of it: without network policy, team B's pod can reach team A's Service by cluster IP no matter what the ArgoCD UI shows them. Two pieces close that, and **one without the other does nothing**:

1. `networkPolicy.enabled: true` in the service's values (default), which renders a default-deny plus the flows a service actually needs.
2. Enforcement on the VPC CNI addon — `enableNetworkPolicy = "true"` in `terraform/eks.tf`. EKS ships with this **off**; until it is on, NetworkPolicies apply cleanly and enforce nothing.

Check enforcement on any cluster before trusting a policy:

```sh
kubectl -n kube-system get ds aws-node \
  -o jsonpath='{.spec.template.spec.containers[1].args}' | tr ',' '\n' | grep network-policy
```

### Measured behaviour

Tested on a live cluster, from a pod in another namespace against a running service:

| | Without policy | With policy, no load balancer | With policy, behind an ALB |
|---|---|---|---|
| Other namespace → service port | **200** | **blocked** | **200** |
| Other namespace → pod IP, service port | **200** | **blocked** | 200 |
| Other namespace → any other port | 200 | **blocked** | **blocked** |
| App's own health probes | fine | fine | fine |
| DNS and outbound internet | fine | fine | fine |

The one gap is the middle-right cell, and it is worth understanding rather than working around. With `target-type: ip` the ALB connects straight to the pod IP from its own ENI, so the policy must allow that ENI's address range — and because the AWS VPC CNI gives **pods** addresses from the same VPC, any range wide enough to admit the load balancer also admits other teams' pods, on that one port.

Three honest ways to handle it:

- **Services with no load balancer get no exception at all** and are fully isolated. This is automatic — the rule is only emitted when `ingress.enabled` is true.
- **Internet-facing services**: set `networkPolicy.loadBalancerCidrs` to your **public** subnet CIDRs. Those host no pods, so the isolation becomes complete.
- **Internal ALBs** share private subnets with pods, so the exposure stands. Mutual TLS between services is the real answer at that point, not a wider NetworkPolicy.

## What this still does NOT isolate

- **Node-level isolation.** All teams' pods share nodes. A team needing hard separation wants its own node group with taints, or its own cluster.
- **The gitops repo.** Every team's values files live in one repo only the platform team can write, so teams do not edit each other's config because they cannot edit any of it. If you later give teams write access to their own directories, add `CODEOWNERS` per path — the AppProject does nothing to protect a file in git.
