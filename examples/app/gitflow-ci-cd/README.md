# Combined GitFlow Application CI/CD Example (`examples/app/gitflow-ci-cd/`)

Single-file **GitFlow** CI/CD pipeline supporting all GitFlow branches:
- `develop` → `CI` → `Deploy_dev` (Azure Web App)
- `release/*` → `CI` → `Deploy_staging` (VM over SSH + OWASP ZAP DAST)
- `main` → `CI` → `Approval_prod` (`ManualValidation@1`) → `Deploy_prod` (Azure Web App)
- `hotfix/*` → `CI` validation before PR into `main` and `develop`
