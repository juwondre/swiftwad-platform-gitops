# Networking — two planes, deliberately separated

The platform carries two kinds of traffic with opposite exposure requirements, and they must never share an entry point:

| | **Platform plane** (tooling) | **Service plane** (application workloads) |
|---|---|---|
| What | ArgoCD, Kargo, Grafana, Atlantis | The services this platform deploys |
| Who reaches it | Staff **on the corporate network only** — never the internet | The internet, or whoever the product serves |
| Load balancer | **internal** ALB, private subnets only | **internet-facing** ALB, public subnets |
| DNS | Private hosted zone (`*.platform.<domain>`) | Public zone (`*.<domain>` or per-product) |
| WAF | Not required (no public surface) | **Required** — this is where it earns its keep |
| Ingress group | `platform-internal` | `apps-internal` (default) or `apps-public` |

Rule: **nothing in the platform plane is ever internet-facing.** A tool that manages deployments is a control plane; exposing it publicly means the only thing between an attacker and your delivery pipeline is an OAuth flow.

---

## Platform plane

**Ingress**: every platform UI sets `alb.ingress.kubernetes.io/scheme: internal` and joins the shared `platform-internal` ingress group — one internal ALB serving `argocd`, `kargo`, and `grafana` by host header (one ALB instead of three, ~$36/month saved).

**Subnets**: the ALB lives in the private subnets. There is no route from the internet to it; a misconfigured security group cannot accidentally expose it, because no public path exists at all.

**DNS**: a **Route53 private hosted zone** for `platform.<domain>`, associated with the VPC. Records resolve only from inside the VPC or from networks that forward DNS to it.

A private zone must name its VPC at creation time, so on a new account terraform creates the zone itself (`create_platform_zone = true`) and records the id back into the environment sheet. When corporate IT already owns the subdomain, set it to `false`, supply the zone id, and terraform only associates the cluster VPC with their zone.

One external-dns instance serves **both** planes — it has to, since the same controller reconciles application Ingresses on the public domain and platform Ingresses on the private one. It runs with two `domainFilters` and two `zoneIdFilters` (public zone + platform zone) rather than a zone-type filter; naming the zone ids explicitly means nothing else in the account is reachable by it.

**Reaching it from a laptop** — one of:
1. **VPN into the VPC** (site-to-site, or AWS Client VPN). DNS resolution over the VPN needs a **Route53 Resolver inbound endpoint** so corporate resolvers can forward `platform.<domain>` queries into the VPC.
2. **kubectl port-forward** — always works, needs only cluster access, ideal for break-glass and small teams.

**What to ask IT for**, when they own the subdomain rather than us:

1. The **hosted zone id** for `platform.<domain>`, and confirmation it is a *private* zone.
2. **VPC association authorization** if the zone lives in a different AWS account — the zone's owner must run `aws route53 create-vpc-association-authorization --hosted-zone-id <zone> --vpc VPCRegion=<region>,VPCId=<our vpc>` before our association can succeed. This is the common case in a multi-account org, and the association fails with a bare `AccessDenied` until they do.
3. **Resolver reach**: whether corporate DNS forwards `platform.<domain>` into the VPC. If not, we need a Route53 Resolver inbound endpoint and a forwarding rule on their side — otherwise the names resolve only from inside the VPC and staff on the VPN still can't reach the tools.

Each org runs its own instance of this, so the zone is `platform.<their domain>` — `argocd.a.org` for one org, `argocd.b.com` for another. There is no shared platform domain across orgs by design.

**Certificates**: an ACM cert still terminates TLS at the internal ALB. Private endpoints deserve TLS too — it's the same cost and stops in-network sniffing.

## The Atlantis exception

Atlantis is the one component that needs **inbound from GitHub** (webhooks), which conflicts with "nothing public." We keep Atlantis and constrain it, rather than replacing it: the plan/apply-by-comment workflow and per-project state locking are what make infra changes reviewable, and GitHub Actions would trade that for privacy we can get another way.

**How it is constrained** (this is what the bootstrap configures, not a suggestion):

- The Atlantis Service carries `service.beta.kubernetes.io/aws-load-balancer-scheme: internet-facing` — deliberate and the only such annotation in the platform plane — with `loadBalancerSourceRanges` set to GitHub's **published hook CIDRs**, fetched at install time from `gh api meta --jq .hooks`. Everything else is dropped at the load balancer, before Atlantis sees a packet.
- The webhook secret is validated on every delivery, so a request from an allowed CIDR still has to be genuinely from our repo.
- Atlantis holds no long-lived AWS keys: it assumes its role through IRSA.
- Nothing else in the VPC is reachable from outside. The ALB serving ArgoCD, Kargo, and Grafana stays `internal` with no public route at all.

Verified live: a `curl` from a laptop times out at the load balancer, a GitHub ping returns 200, and a real pull request produces a plan comment.

**Re-check the CIDR list when GitHub changes it.** The allowlist is a snapshot; `gh api meta --jq .hooks` is the source of truth and GitHub does add ranges. If webhooks start failing with no delivery reaching Atlantis, compare the list before debugging anything else.

If a future policy forbids *any* inbound, the escape hatch is a webhook relay — API Gateway (HTTP API) → VPC Link → internal NLB → Atlantis — which exposes a managed endpoint instead of a load balancer while keeping Atlantis itself unreachable.

## Service plane — how applications reach the world

**Ingress**: a service opts in per environment with `ingress.public: true` in its values file, which sets `scheme: internet-facing`, joins the shared `apps-public` ingress group, and attaches the WAF. The default is `public: false` — an internal ALB, right for internal APIs and for staging copies of public services. Because the default is internal, going public is always a visible line in a reviewed diff rather than something that happens by omission.

**Subnets**: public ALBs live in public subnets; **nodes always stay private**. Traffic path: internet → ALB (public subnet) → pod IP (private subnet). No node is ever directly reachable.

**TLS**: ACM wildcard for the public domain, terminated at the ALB. HTTP redirects to HTTPS by default.

**WAF**: attached to the `apps-public` ALB only — AWS managed rule sets plus per-IP rate limiting. This is the only ALB with a route from the internet, so it is the only one where a WAF buys anything. The platform ALB deliberately has none: there is nothing to protect it from.

**Optional edge layer**: for products needing caching, DDoS absorption, or global latency, put CloudFront in front of the public ALB (origin = ALB, custom header shared secret so the ALB rejects direct access). Add it per-product rather than platform-wide.

**Isolation between services**: each service gets its own namespace, its own ArgoCD project boundary, and a default-deny `NetworkPolicy` from the app chart — ingress only from the load balancer (and only when the service has one), egress to DNS and outbound.

This is enforced only because the VPC CNI addon is configured with `enableNetworkPolicy = "true"`. EKS ships with it off, and with it off NetworkPolicies enforce nothing while looking like they do. A service with no load balancer in front of it is fully unreachable from other namespaces; one behind an ALB stays reachable on its service port from inside the VPC. `MULTI-TEAM.md` has the measured numbers and how to close that last gap.

**Egress**: all outbound traffic leaves through the NAT gateway with a **stable Elastic IP** — useful when a third-party dependency requires IP allowlisting. VPC endpoints for S3/ECR/STS keep AWS-bound traffic off the NAT (cheaper, and it removes NAT from the critical path).

## Diagram

```
                    ┌──────────────── internet ────────────────┐
                    │                                          │
              [WAF] │                                          │ (no path)
                    ▼                                          ✗
        ┌───────────────────────┐                  ┌───────────────────────┐
        │ ALB  apps-public      │                  │ ALB  platform-internal│
        │ public subnets        │                  │ private subnets       │
        │ *.<domain>            │                  │ *.platform.<domain>   │
        └───────────┬───────────┘                  └───────────┬───────────┘
                    │                                          │
                    │                              corporate VPN / port-forward
                    ▼                                          ▼
        ┌─────────────────────────────────────────────────────────────────┐
        │  EKS nodes — PRIVATE subnets only                               │
        │  service namespaces (one per service, own ArgoCD proj) │ platform ns │
        └─────────────────────────────────────────────────────────────────┘
                    │ egress via NAT (stable EIP) + VPC endpoints
                    ▼
              third parties / AWS APIs
```

## Cost note

Two shared ALBs (one per plane) rather than one per service: ~$36/month total instead of ~$18 per service. Ingress `group.name` is what makes that possible — services join a group rather than provisioning their own.
