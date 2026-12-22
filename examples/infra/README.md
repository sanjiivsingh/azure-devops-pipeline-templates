# Infrastructure Pipeline Examples (`examples/infra/`) — Trunk-Based

Copy-pasteable, variable-driven Azure DevOps pipelines for **Infrastructure (Terraform on Azure)** following **Trunk-Based Development**:
- Short-lived `feature/*` branches open PRs into `main` (validated by `pr-validation/`).
- Merging to `main` triggers `trunk-ci-cd/` (`Scan → Dev → Staging → Approval → Prod`).

| Example | Purpose |
|---|---|
| [`pr-validation/`](pr-validation/README.md) | PR validation (`Scan` + `Plan` only, never `Apply`) |
| [`trunk-ci-cd/`](trunk-ci-cd/README.md) | Trunk-based promotion (`Scan` → `Dev` → `Staging` → `Manual Approval` → `Prod`) |
| [`cd-release/`](cd-release/README.md) | On-demand single-environment CD release (`dev`, `staging`, or `prod`) |
