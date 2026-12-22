# Pipeline Examples (`examples/`)

Ready-to-use, copy-pasteable Azure DevOps pipelines driven by **`variables:`** and **Variable Groups (`- group: vg-...`)** for both **Infrastructure (Terraform)** and **Application CI/CD**.

## Infrastructure (`examples/infra/`)

| Example | Purpose | When to Use |
|---|---|---|
| [`infra/pr-validation/`](infra/pr-validation/README.md) | PR Validation (Scan + Plan only) | Branch policy on `main`—never runs `apply`. |
| [`infra/ci-cd/`](infra/ci-cd/README.md) | Full Promotion (`Scan → Dev → Staging → Approval → Prod`) | Automated trunk-based Terraform promotion. |
| [`infra/cd-release/`](infra/cd-release/README.md) | On-Demand Environment Release | Manual/scheduled release for a single selected environment (`dev`, `staging`, `prod`). |

## Application (`examples/app/`)

| Example | Purpose | When to Use |
|---|---|---|
| [`app/pr-validation/`](app/pr-validation/README.md) | PR Validation (Lint + Tests + Trivy/Gitleaks) | Fast PR feedback without publishing artifacts or pushing images. |
| [`app/ci/`](app/ci/README.md) | Continuous Integration (Build + Scan + Publish/Push) | Builds and publishes artifacts or Docker images on `main`. |
| [`app/cd/`](app/cd/README.md) | Continuous Deployment (`Web App` / `VM SSH` / `AKS`) | Multi-environment deployment with `ManualValidation@1` before `prod`. |
| [`app/ci-cd/`](app/ci-cd/README.md) | Combined CI + CD in one file | Single-file application CI/CD (`Build → Dev → Staging VM SSH → Approval → Prod`). |

## Advanced / Custom Composition Examples

| Example | Layer | When to Use |
|---|---|---|
| [`queue-time-parameters/`](queue-time-parameters/README.md) | Stages | UI checkboxes for scanners and dropdown for target environment. |
| [`job-templates/`](job-templates/README.md) | Jobs | Mixing Terraform jobs with custom verification jobs in custom stages. |
| [`task-templates/`](task-templates/README.md) | Tasks | Full step-level control inside custom jobs. |
