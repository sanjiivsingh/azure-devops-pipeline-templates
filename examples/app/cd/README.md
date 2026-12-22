# Application CD Example (`examples/app/cd/`)

Dedicated Continuous Deployment pipeline that promotes an application artifact across `dev` (Azure Web App), `staging_vm` (VM via `CopyFilesOverSSH@0` + `SSH@0`), and `prod` (Azure Web App with `ManualValidation@1` gate).

## Why Use Separate CI and CD Pipelines?
- **Separation of duties**: Build/test runs in CI; release promotion and approvals run in CD.
- **Variable-driven**: All service connections, app names, SSH endpoints, and approvers are centralized in `variables:` (or Variable Groups).
