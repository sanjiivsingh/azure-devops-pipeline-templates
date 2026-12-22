# Application CI/CD Templates (`application/`)

Generic, reusable Azure DevOps YAML templates for **Application Build, Test, Security Scanning, Containerization, and Deployment**, organized into the same three layers as `terraform/`:

- [`tasks/`](tasks/README.md) — Language builds (`.NET`, `Node.js`, `Python`), Docker build/push, security scanning (`Trivy`, `Gitleaks`), artifacts, and Azure deployments (`Web App`, `AKS`).
- [`jobs/`](jobs/README.md) — Cohesive CI (`app-build-test`, `app-container-build`) and CD (`app-deploy`) jobs.
- [`stages/`](stages/README.md) — End-to-end `ci.yml`, `cd.yml`, and `deploy-environments.yml` orchestrator.

## Why Separate `application/` from `terraform/`?

- **Clean separation of concerns**: Infrastructure teams and application teams evolve their toolchains independently while sharing one central template repository.
- **Shared governance**: Both `terraform/` and `application/` follow the same naming conventions, security-first scanning defaults, and `ManualValidation@1` approval gates (in fact, `application/stages/deploy-environments.yml` reuses `terraform/stages/manual-approval.yml` directly).

## How to Use

See [`../examples/application-pipeline/azure-pipelines.yml`](../examples/application-pipeline/azure-pipelines.yml) for a complete CI → Dev → Manual Approval → Prod pipeline.
