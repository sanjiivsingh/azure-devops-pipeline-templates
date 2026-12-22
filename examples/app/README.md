# Application Pipeline Examples (`examples/app/`)

Copy-pasteable, variable-driven Azure DevOps pipelines for **Application CI/CD**:

- [`pr-validation/`](pr-validation/README.md) — PR validation (Lint, Unit Tests, Trivy + Gitleaks scan, no publish/push)
- [`ci/`](ci/README.md) — Continuous Integration (Build, Test, Scan, Publish Artifact / Docker Push)
- [`cd/`](cd/README.md) — Continuous Deployment (`Dev Web App` → `Staging VM SSH` → `Manual Approval` → `Prod Web App`)
- [`ci-cd/`](ci-cd/README.md) — Combined single-file CI + CD pipeline
