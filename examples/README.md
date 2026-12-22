# Pipeline Examples (`examples/`)

Ready-to-use reference pipelines showing how to consume this repository's **Terraform** and **Application** templates at every layer (**stages**, **jobs**, and **tasks**).

## Which Example Should I Choose?

| Example | Layer | When to Use |
|---|---|---|
| [`consumer-project/`](consumer-project/README.md) | **Stages** | Simplest single-environment Terraform pipeline consumed from a separate repository. |
| [`multi-environment-stages/`](multi-environment-stages/README.md) | **Stages** | Multi-environment Terraform (`dev` → `staging` → `prod`) with `deploy-environments.yml` and `approvalRequired: true` on `prod`. |
| [`queue-time-parameters/`](queue-time-parameters/README.md) | **Stages** | Self-service pipeline with Azure DevOps UI checkboxes for security scanners and a dropdown for target environment. |
| [`job-templates/`](job-templates/README.md) | **Jobs** | Custom stages combining `tfscan`, `tfplan`, `manual-approval`, `tfapply`, and custom verification jobs. |
| [`task-templates/`](task-templates/README.md) | **Tasks** | Full step-level control inside custom jobs (custom pools, custom `manual-approval` server job, selective scanners). |
| [`application-pipeline/`](application-pipeline/README.md) | **Stages (App)** | End-to-end Application CI/CD (build, test, Trivy/Gitleaks, multi-environment Web App/AKS deploy with approval). |
