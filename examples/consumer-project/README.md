# Consumer project example

This example belongs in a **separate Terraform application/infrastructure repository**. It demonstrates consuming the central template repository without copying its `tasks/`, `jobs/`, or `stages/` folders.

## Example repositories

- Template repository: `PlatformEngineering/azure-devops-pipeline-templates`
- Consumer repository: `workload-infrastructure`

Both are assumed to be in the same Azure DevOps organization. Replace these example names with your actual project and repository names.

## How it works

1. The `resources.repositories` declaration gives this pipeline access to the central template repository.
2. `repository: terraformTemplates` defines the alias used after `@` in template references.
3. `ref` pins the template source to a branch or tag. For production, pin to a protected release branch or tag.
4. Each template job checks out `self` (the consumer repository), and Terraform commands run against its `environments/dev` folder using `$(Build.SourcesDirectory)`.
5. The templates themselves are resolved from the central repository using references such as `terraform/stages/plan.yml@terraformTemplates`.

## Required changes before running

- Change `PlatformEngineering/azure-devops-pipeline-templates` to the actual `<ProjectName>/<RepositoryName>` in your Azure DevOps organization.
- Update `serviceConnection` (`sc-azure-workload-dev`), `backendServiceConnection` (`sc-azure-tfstate-shared`), and remote state backend values (`rg-tfstate-shared-eus-001`, `sttfstatesharedeus001`, `tfstate`, `workload-dev.terraform.tfstate`).
- Set `backendAzureRmUseEntraIdForAuthentication: true` if your organization uses Entra ID RBAC for Terraform remote state.
- Ensure the agent (`azdo-selfhosted-linux`) has Terraform and the enabled scanners (`tflint`, `trivy`, `checkov`, `gitleaks`) installed.
- Create the Azure DevOps Environment specified by `environment` and configure approvals/checks for `staging` and `prod`.

## Related examples

- [`examples/multi-environment-stages/`](../multi-environment-stages/azure-pipelines.yml) — Dev → Staging → Prod orchestrator
- [`examples/queue-time-parameters/`](../queue-time-parameters/azure-pipelines.yml) — Queue-time UI checkboxes & environment dropdown
- [`examples/job-templates/`](../job-templates/azure-pipelines.yml) — Composing job templates inside custom stages
- [`examples/task-templates/`](../task-templates/azure-pipelines.yml) — Composing individual task templates inside custom jobs
