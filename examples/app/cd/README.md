# Application GitFlow CD Example (`examples/app/cd/`)

Dedicated **GitFlow** Continuous Deployment pipeline that routes each branch to its target environment:
- `develop` → `Deploy_dev` (Azure Web App)
- `release/*` → `Deploy_staging` (VM via `CopyFilesOverSSH@0` + `SSH@0` + OWASP ZAP DAST)
- `main` → `Approval_prod` (`ManualValidation@1`) → `Deploy_prod` (Azure Web App)
