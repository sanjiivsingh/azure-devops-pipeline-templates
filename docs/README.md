# Documentation Manual (`docs/`)

This manual is the authoritative reference for adopting, configuring, and operating `azure-devops-pipeline-templates` across Infrastructure (Terraform) and Application CI/CD workloads.

## Manual Chapters

| Chapter | Audience | Covers |
|---|---|---|
| [1. Getting Started & Day-1 Setup](getting-started.md) | Platform & DevOps Engineers | Extensions, Service Connections, Entra ID RBAC, Variable Groups, Self-hosted Agent tools, Environments & Branch Policies |
| [2. Terraform Pipeline Manual](terraform-manual.md) | Infra / Cloud Engineers | `scan`, `plan`, `manual-approval`, `apply`, `deploy-environments`, Security Scanners, Backend Auth |
| [3. Application CI/CD Manual](application-manual.md) | App Developers & Release Engineers | `.NET` / `Node.js` / `Python` / `custom` CI, Docker, Web App / AKS / VM SSH CD, Multi-Env Promotion |
| [4. OWASP DevSecOps Security Manual](security-devsecops-manual.md) | Security & DevSecOps | SAST (Semgrep, SonarQube), SCA (Dependency-Check, Grype), SBOM (Syft), IaC (Trivy/Checkov/TFLint), Secrets (Gitleaks, TruffleHog), DAST (OWASP ZAP) |
| [5. Security Tools: Know-Hows & Whys](security-tools-guide.md) | Everyone | Brief overview of what each security tool does, why to use it, and how to enable it |
| [6. Troubleshooting & FAQ](troubleshooting-and-faq.md) | Everyone | Compile-time vs Runtime variables, `pool: server`, Cross-project permissions, Stale plans, Scanner exit codes |
