# Job Templates Example (`examples/job-templates/`)

Demonstrates consuming **job templates** (`infrastructure/jobs/*.yml` and `common/jobs/manual-approval.yml`) inside your own custom stages.

## Why Use Job Templates?

- You want custom stage names (like `ValidateAndScan` and `DeployDev`) or want to run **custom jobs** (such as a post-deploy smoke test) alongside Terraform jobs in the same stage.

## How It Works

1. **Stage `ValidateAndScan`**:
   - Runs `infrastructure/jobs/tfscan.yml` with `runTflint`, `runTrivy`, and `runCheckov` enabled (`runGitleaks: false`).
   - Runs `infrastructure/jobs/tfplan.yml` (omitting `backendServiceConnection` so it falls back to `serviceConnection`).
2. **Stage `DeployDev`**:
   - Runs `common/jobs/manual-approval.yml` on `pool: server` (`ApproveDev`).
   - Runs `infrastructure/jobs/tfapply.yml` (`ApplyDev`) with `dependsOn: [ApproveDev]`.
   - Runs a custom `PostDeployCheck` job with `dependsOn: ApplyDev`.
