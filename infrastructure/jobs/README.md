# Infrastructure Jobs (`infrastructure/jobs/`)

Reusable `jobs:` templates that compose task templates into complete, self-contained Terraform and approval jobs.

## Why Use Job Templates?

- You want to **define your own stages** (for example, combining `tfscan.yml` and `tfplan.yml` into a single `ValidateAndPlan` stage, or adding a custom smoke-test job after `tfapply.yml`).
- You need per-job `dependsOn` or `pool` overrides within a custom stage.

## Available Jobs

| Template | Purpose | Key Behavior |
|---|---|---|
| [`tfscan.yml`](tfscan.yml) | Lint & security scan job | Runs only the enabled scanners (`runTflint`, `runTrivy`, `runCheckov`, `runGitleaks`) and publishes JSON reports. If all four toggles are `false`, the job is omitted completely. |
| [`tfplan.yml`](tfplan.yml) | Plan job | Checks out `self`, installs Terraform, runs `fmt`, `init`, `validate`, `plan`, and publishes the `tfplan` artifact. |
| [`tfapply.yml`](tfapply.yml) | Deployment job (`deployment:`) | Targets an Azure DevOps `environment` (enabling UI Approvals & Checks), initializes the backend, downloads `tfplan`, and applies it. |
| [`manual-approval.yml`](manual-approval.yml) | Server approval gate (`pool: server`) | Pauses the pipeline with `ManualValidation@1` until an approver reviews and approves or rejects. |

## How to Use

- All job templates accept `jobName`, `dependsOn`, and (except `manual-approval.yml`, which uses `pool: server`) an optional `pool` object.
- In `tfplan.yml` and `tfapply.yml`, `backendServiceConnection` is optional and automatically falls back to `serviceConnection` if omitted.
- See [`../../examples/job-templates/azure-pipelines.yml`](../../examples/job-templates/azure-pipelines.yml) for a working example.
