# Application PR Validation Example (`examples/app/pr-validation/`)

Fast Pull Request validation pipeline for application repositories (`Node.js`, `.NET`, `Python`, or `custom`).

## Why Use This Pattern?
- Runs lint, unit tests, Trivy filesystem scan, and Gitleaks secret scan on every PR.
- Sets `publishArtifact: false` and `buildContainer: false` so PR builds don't pollute artifact feeds or container registries.
