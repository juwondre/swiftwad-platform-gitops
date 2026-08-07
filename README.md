# swiftwad-platform-gitops

Deployment config for the juwondre delivery platform. ArgoCD (hub on swiftwad-staging) watches this repo and reconciles both clusters. Application repos have no write access here — Kargo commits image tags; humans change everything else by PR.

- `charts/app-template/` — the one chart every service deploys through; conformance enforced by its schema and hardcoded security context.
- `envs/{dev,staging}/<service>.yaml` — per-environment values. Tags are Kargo's; the rest is yours by PR.
- `argocd/` — AppProjects, Applications, platform components (managed by the root app-of-apps).
- `kargo/` — promotion pipeline: dev auto-promotes, staging gated on the promote verb.
- `bootstrap/` — ArgoCD/Kargo install values, applied by the infra repo's bootstrap script.
- `docs/SERVICE-CONTRACT.md` — what a service must meet before onboarding.
- `docs/MULTI-TEAM.md` — how teams are isolated from each other, and how to add one.
