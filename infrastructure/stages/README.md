# Infrastructure Stages (`infrastructure/stages/`)

High-level `stages:` templates for rapid, standardized Terraform pipeline onboarding.

## Why Use Stage Templates?

- **Fastest adoption**: Consumer repositories only pass parameters—no need to wire individual tasks or jobs.
- **Multi-environment scalability**: Every stage template exposes `stageName`, `stageDisplayName`, `dependsOn`, `condition`, `jobName`, and `pool`, so you can instantiate multiple environments in one pipeline without stage name collisions.

## Available Stages

| Template | Purpose | Key Features |
|---|---|---|
| [`scan.yml`](scan.yml) | Security & lint stage | Parameterized tool selection (`runTflint`, `runTrivy`, `runCheckov`, `runGitleaks`). Auto-skipped if all four are `false`. |
| [`plan.yml`](plan.yml) | Terraform Plan stage | Runs `tfplan.yml`, saves and publishes the `tfplan` artifact. |
| [`manual-approval.yml`](manual-approval.yml) | Human approval stage | Runs `ManualValidation@1` on `pool: server` before Apply. |
| [`apply.yml`](apply.yml) | Terraform Apply stage | Runs `tfapply.yml` against a named Azure DevOps `environment` using the saved `tfplan` artifact. |
| [`deploy-environments.yml`](deploy-environments.yml) | Multi-environment orchestrator | Accepts an `environments` list and loops with `${{ each env in parameters.environments }}` to generate `Plan_<env>`, optional `Approval_<env>` (`approvalRequired: true`), and `Apply_<env>`. |

## How to Use

- PR Validation (Scan + Plan only): [`../../examples/infra/pr-validation/azure-pipelines.yml`](../../examples/infra/pr-validation/azure-pipelines.yml)
- Multi-environment Trunk-Based CI/CD (`dev` → `staging` → `prod`): [`../../examples/infra/trunk-ci-cd/azure-pipelines.yml`](../../examples/infra/trunk-ci-cd/azure-pipelines.yml)
- On-demand CD release: [`../../examples/infra/cd-release/azure-pipelines.yml`](../../examples/infra/cd-release/azure-pipelines.yml)
- Queue-time UI selection: [`../../examples/queue-time-parameters/azure-pipelines.yml`](../../examples/queue-time-parameters/azure-pipelines.yml)
