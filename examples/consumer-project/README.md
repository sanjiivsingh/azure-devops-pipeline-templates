# Consumer project example

This example belongs in a **separate Terraform application/infrastructure repository**. It demonstrates consuming the central template repository without copying its `tasks/`, `jobs/`, or `stages/` folders.

## Example repositories

- Template repository: `PlatformEngineering/terraform-pipeline-templates`
- Consumer repository: `nextops-infrastructure`

Both are assumed to be in the same Azure DevOps organization. Replace these example names with your actual project and repository names.

## How it works

1. The `resources.repositories` declaration gives this pipeline access to the central template repository.
2. `repository: terraformTemplates` defines the alias used after `@` in template references.
3. `ref` pins the template source to a branch. For production, consider pinning to a protected release branch or tag.
4. The consumer repository is checked out by the jobs in the templates (`checkout: self`).
5. Each template job checks out `self` (the consumer repository), and Terraform commands run against its `environments/dev` folder using `$(Build.SourcesDirectory)`.
6. The templates themselves are resolved from the central repository using references such as `terraform/stages/plan.yml@terraformTemplates`.

## Required changes before running

- Change `PlatformEngineering/terraform-pipeline-templates` to the actual `<ProjectName>/<RepositoryName>` in your Azure DevOps organization.
- The example uses `$(Build.SourcesDirectory)/environments/dev`; this assumes the Terraform configuration is under `environments/dev` in the consumer repository. Adjust the path if your layout differs.
- Update service connection and remote state backend values.
- Ensure the service connection has the required permissions for the backend and target subscription.
- Ensure the agent has Terraform, TFLint and Trivy installed.
- Create the Azure DevOps Environment specified by `environment` and configure approvals/checks as required.
- Run Scan and Plan first. Enable Apply only after reviewing the saved plan artifact.

## Cross-project and cross-organization access

For repositories in another Azure DevOps project within the same organization, the pipeline identity must have permission to read the template repository. The first use may require the repository resource to be authorized for the pipeline.

For a repository in another Azure DevOps organization, configure an appropriate service connection and add its `endpoint` to the repository resource. The service connection must be authorized for this pipeline and have read access to the template repository.

## Template versioning

Avoid using an unprotected moving branch for production workloads. Use a protected branch or release tag and update the `ref` deliberately when adopting a tested template release.
