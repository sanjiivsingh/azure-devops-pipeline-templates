# Infrastructure Pipeline Examples (`examples/infra/`)

Copy-pasteable, variable-driven Azure DevOps pipelines for **Infrastructure (Terraform on Azure)**:

- [`pr-validation/`](pr-validation/README.md) — PR validation (`Scan` + `Plan` only, never `Apply`)
- [`ci-cd/`](ci-cd/README.md) — Full promotion (`Scan` → `Dev` → `Staging` → `Manual Approval` → `Prod`)
- [`cd-release/`](cd-release/README.md) — On-demand single-environment CD release (`dev`, `staging`, or `prod`)
