# 4. Troubleshooting & FAQ

## 4.1 `ManualValidation@1` fails with "Task ManualValidation is not supported on agent pool"
- **Cause**: `ManualValidation@1` is an agentless server task and **cannot** run on a self-hosted or Microsoft-hosted VM agent.
- **Fix**:
  - Use [`terraform/stages/manual-approval.yml`](../terraform/stages/manual-approval.yml) or [`terraform/jobs/manual-approval.yml`](../terraform/jobs/manual-approval.yml) (they set `pool: server` automatically).
  - If calling [`terraform/tasks/manual-approval.yml`](../terraform/tasks/manual-approval.yml) directly, set `pool: server` on that specific `job:`.

## 4.2 Why do `variables:` (`$(var)`) not work inside `${{ if ... }}` or `environment:`?
- **Cause**: Azure DevOps expands `${{ ... }}` at **compile time** (before the pipeline starts), whereas `$(var)` and Variable Groups are expanded at **runtime** on the agent.
- **Rule of thumb**:
  - Pass `$(var)` for **runtime string inputs** (`workingDirectory`, `serviceConnection`, `backendKey`, `appName`, `sshEndpoint`, `notifyUsers`).
  - Pass **`parameters:`** (`${{ parameters.targetEnvironment }}`, `${{ parameters.runCheckov }}`) for **compile-time structures** (`stageName`, `dependsOn`, `environment:`, `${{ if ... }}`).

## 4.3 `tflint`, `trivy`, `checkov`, or `gitleaks`: command not found
- **Cause**: The binary is not installed or not on `PATH` on your self-hosted agent.
- **Fix**: Install the tool on the agent, or disable it by setting `runCheckov: false` / `runGitleaks: false`.

## 4.4 Terraform Apply fails with "Saved plan is stale"
- **Cause**: State changed between `Plan` and `Apply` (for example, another pipeline or manual change modified state).
- **Fix**: Rerun the pipeline from the `Plan` stage so a fresh `tfplan` artifact is generated.

## 4.5 Cross-project template repository access denied
- **Cause**: The pipeline's build service identity lacks Read access to `azure-devops-pipeline-templates`.
- **Fix**: Authorize the repository resource in Azure DevOps Pipeline settings, and grant `<Project> Build Service` Read permission on the template repository.

## 4.6 Why are `serviceConnection` and `backendServiceConnection` separate?
- `backendServiceConnection` authenticates `terraform init` to the **remote state Storage Account**.
- `serviceConnection` authenticates `terraform plan` / `apply` to the **target Azure subscription**.
- If both use the same service connection, omit `backendServiceConnection` in job/stage templates and it will automatically fall back to `serviceConnection`.
