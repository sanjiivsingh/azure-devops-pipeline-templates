# Application CI Example (`examples/app/ci/`)

Continuous Integration pipeline triggered on `main` that builds, tests, scans (`Trivy` + `Gitleaks`), and publishes a deployable artifact (and optionally builds/pushes a Docker image).
