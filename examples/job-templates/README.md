# Job Templates Example (`examples/job-templates/`)

Demonstrates consuming **job templates** (`terraform/jobs/*.yml`) inside your own custom stages.

## Why Use Job Templates?

- You want custom stage names (like `ValidateAndScan` and `DeployDev`) or want to run **custom jobs** (such as a post-deploy smoke test) alongside Terraform jobs in the same stage.

## How It Works

1. **Stage `ValidateAndScan`**:
   - Runs `terraform/jobs/tfscan.yml` with `runTflint`, `runTrivy`, and `runCheckov` enabled (`runGitleaks: false`).
   - Runs `terraform/jobs/tfplan.yml` (omitting `backendServiceConnection` so it falls back to `serviceConnection`).
2. **Stage `DeployDev`**:
   - Runs `terraform/jobs/manual-approval.yml` on `pool: server` (`ApproveDev`).
   - Runs `terraform/jobs/tfapply.yml` (`ApplyDev`) with `dependsOn: [ApproveDev]`.
   - Runs a custom `PostDeployCheck` job with `dependsOn: ApplyDev`.
