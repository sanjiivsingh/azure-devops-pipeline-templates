# Application Stages (`application/stages/`)

High-level `stages:` templates for end-to-end Application CI/CD pipelines.

## Why Use Stage Templates?

- **Consistent CI/CD across teams**: Every application repo gets standardized build, test, Trivy/Gitleaks scanning, optional Docker image publishing, and multi-environment promotion without maintaining boilerplate YAML.

## Available Stages

| Template | Purpose | Key Features |
|---|---|---|
| [`ci.yml`](ci.yml) | Build, test, scan & publish stage | Supports `dotnet`, `node`, `python`, `custom`, plus optional `buildContainer: true` to chain `app-container-build.yml` after tests pass. |
| [`cd.yml`](cd.yml) | Single-environment deploy stage | Wraps `app-deploy.yml` for `webapp`, `aks`, `vm` (SSH), or `custom` targets against an Azure DevOps `environment`. |
| [`deploy-environments.yml`](deploy-environments.yml) | Multi-environment CD orchestrator | Loops over `environments` (`${{ each env in parameters.environments }}`) to generate `Deploy_<env>` stages, automatically inserting `Approval_<env>` (`ManualValidation@1`) when `approvalRequired: true`. |

## How to Use

See [`../../examples/app/gitflow-ci-cd/azure-pipelines.yml`](../../examples/app/gitflow-ci-cd/azure-pipelines.yml) for a full GitFlow working example.
