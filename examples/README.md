# Pipeline Examples (`examples/`)

Ready-to-use, copy-pasteable Azure DevOps pipelines driven by **`variables:`** and **Variable Groups (`- group: vg-...`)**, organized by branching strategy:

- **Infrastructure (`examples/infra/`) — Trunk-Based Development (`main`)**
- **Application (`examples/app/`) — GitFlow (`develop`, `release/*`, `hotfix/*`, `main`)**

## Infrastructure — Trunk-Based (`examples/infra/`)

| Example | Trigger / Branch | Purpose |
|---|---|---|
| [`infra/pr-validation/`](infra/pr-validation/README.md) | PR → `main` | Scan + Plan only (never runs `apply`). |
| [`infra/trunk-ci-cd/`](infra/trunk-ci-cd/README.md) | Merge → `main` | Full trunk promotion (`Scan → Dev → Staging → Approval → Prod`). |
| [`infra/cd-release/`](infra/cd-release/README.md) | Manual (`trigger: none`) | On-demand single-environment release (`dev`, `staging`, or `prod`). |

## Application — GitFlow (`examples/app/`)

| Example | Trigger / Branch | Purpose |
|---|---|---|
| [`app/pr-validation/`](app/pr-validation/README.md) | PR → `develop`, `release/*`, `hotfix/*`, `main` | Lint + Unit Tests + SAST/Secret scans (no publish/push). |
| [`app/ci/`](app/ci/README.md) | Push → `develop`, `release/*`, `hotfix/*`, `main` | Build + Test + Security Scan + Publish Artifact / Docker Push. |
| [`app/cd/`](app/cd/README.md) | Pipeline completion / release | `develop` → Dev, `release/*` → Staging VM (SSH + ZAP DAST), `main` → Approval → Prod. |
| [`app/gitflow-ci-cd/`](app/gitflow-ci-cd/README.md) | Push → `develop`, `release/*`, `hotfix/*`, `main` | Combined single-file GitFlow CI + branch-routed CD pipeline. |

## Advanced / Custom Composition Examples

| Example | Layer | When to Use |
|---|---|---|
| [`queue-time-parameters/`](queue-time-parameters/README.md) | Stages | UI checkboxes for scanners and dropdown for target environment. |
| [`job-templates/`](job-templates/README.md) | Jobs | Mixing Terraform jobs with custom verification jobs in custom stages. |
| [`task-templates/`](task-templates/README.md) | Tasks | Full step-level control inside custom jobs. |
