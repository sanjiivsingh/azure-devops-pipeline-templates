# Infrastructure Trunk-Based CI/CD Example (`examples/infra/trunk-ci-cd/`)

Trunk-based Terraform promotion pipeline triggered on merges to `main` (`Scan → Dev → Staging → Manual Approval → Prod`), driven by `variables:` / Variable Groups and `infrastructure/stages/deploy-environments.yml`.

## How to Use
1. Copy [`azure-pipelines.yml`](azure-pipelines.yml) to your Terraform repo.
2. Update the `variables:` values (or uncomment `- group: vg-infra-shared`).
3. Create `dev`, `staging`, and `prod` Environments in Azure DevOps (and add Approvals/Checks on `prod`).
