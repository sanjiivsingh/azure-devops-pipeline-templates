# Application Pipeline Examples (`examples/app/`) — GitFlow

Copy-pasteable, variable-driven Azure DevOps pipelines for **Application CI/CD** following **GitFlow**:
- `feature/*` → PR into `develop`
- `develop` → auto-deploys to **Dev**
- `release/*` → deploys to **Staging** (VM over SSH + OWASP ZAP DAST)
- `main` (and `hotfix/*` → PR into `main`/`develop`) → deploys to **Production** after `ManualValidation@1`

| Example | Purpose |
|---|---|
| [`pr-validation/`](pr-validation/README.md) | PR validation targeting `develop`, `release/*`, `hotfix/*`, `main` |
| [`ci/`](ci/README.md) | GitFlow CI (`develop`, `release/*`, `hotfix/*`, `main`) |
| [`cd/`](cd/README.md) | GitFlow branch-routed CD (`develop` → Dev, `release/*` → Staging, `main` → Prod) |
| [`gitflow-ci-cd/`](gitflow-ci-cd/README.md) | Combined single-file GitFlow CI + branch-routed CD |
