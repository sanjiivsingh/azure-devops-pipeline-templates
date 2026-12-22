# 4. OWASP DevSecOps Security Manual (SAST, SCA, SBOM, IaC, Secrets, DAST)

This repository implements open-source security tooling aligned with **OWASP DevSecOps Guidelines** across both **Infrastructure (`infrastructure/`)** and **Application (`application/`)** pipelines. Every scanner is **opt-in / toggleable** via boolean parameters—pick one, many, or none.

> For a brief explanation of **what** each tool does and **why** to choose it, see [5. Security Tools: Know-Hows & Whys](security-tools-guide.md).

---

## 4.1 OWASP DevSecOps Tool Matrix

| OWASP Category | Tool | Template | Applies To | Toggle Parameter |
|---|---|---|---|---|
| **SAST** (Static Application Security Testing) | **Semgrep** | [`common/tasks/security-semgrep.yml`](../common/tasks/security-semgrep.yml) | App & Infra | `runSemgrep` |
| **SAST & Code Quality** | **SonarQube** | [`common/tasks/security-sonarqube.yml`](../common/tasks/security-sonarqube.yml) | App & Infra | `runSonarQube` |
| **IaC Security & Compliance** | **Trivy** | [`infrastructure/tasks/terraform-trivy.yml`](../infrastructure/tasks/terraform-trivy.yml) | Infra & App | `runTrivy` |
| **IaC Policy-as-Code (CIS/Azure)** | **Checkov** | [`infrastructure/tasks/terraform-checkov.yml`](../infrastructure/tasks/terraform-checkov.yml) | Infra | `runCheckov` |
| **IaC Linting** | **TFLint** | [`infrastructure/tasks/terraform-tflint.yml`](../infrastructure/tasks/terraform-tflint.yml) | Infra | `runTflint` |
| **Secret Detection** | **Gitleaks** | [`infrastructure/tasks/terraform-gitleaks.yml`](../infrastructure/tasks/terraform-gitleaks.yml) / [`application/tasks/security-scan.yml`](../application/tasks/security-scan.yml) | Infra & App | `runGitleaks` |
| **Secret Detection (Verified)** | **TruffleHog** | [`common/tasks/security-trufflehog.yml`](../common/tasks/security-trufflehog.yml) | Infra & App | `runTrufflehog` |
| **SCA** (Software Composition Analysis) | **OWASP Dependency-Check** | [`common/tasks/security-owasp-dependency-check.yml`](../common/tasks/security-owasp-dependency-check.yml) | App | `runDependencyCheck` |
| **SCA** (Directory / SBOM / Image) | **Grype** | [`common/tasks/security-grype.yml`](../common/tasks/security-grype.yml) | App & Containers | `runGrype` |
| **SBOM** (Software Bill of Materials) | **Syft** | [`common/tasks/security-sbom-syft.yml`](../common/tasks/security-sbom-syft.yml) | App & Containers | `runSbom` |
| **Container Image Scan** | **Trivy Image** | [`application/tasks/docker-build-push.yml`](../application/tasks/docker-build-push.yml) | App (Docker) | `scanImage` |
| **DAST** (Dynamic Application Security Testing) | **OWASP ZAP** | [`common/tasks/security-owasp-zap.yml`](../common/tasks/security-owasp-zap.yml) | App (Post-Deploy) | `runZapDast` |

---

## 4.2 Recommended Pipeline Placement (Shift-Left → Post-Deploy)

1. **PR Validation**:
   - **Infra**: `TFLint` + `Trivy` + `Checkov` + `Gitleaks` + `Semgrep` (`p/terraform`).
   - **App**: Lint + Unit Tests + `Semgrep` (`auto`) + `Trivy` FS + `Gitleaks`.
2. **CI (`main`)**:
   - **App**: Everything in PR Validation + `OWASP Dependency-Check` (`failOnCvss: '7'`) + `Syft` SBOM (`cyclonedx-json`) + `Trivy Image` (`scanImage: true`).
3. **CD (Dev / Staging)**:
   - **App**: After `app-deploy` finishes on `dev` or `staging`, enable `runZapDast: true` with `zapTargetUrl: 'https://app-workload-dev.azurewebsites.net'` and `zapScanType: 'baseline'` (or `'api'` for OpenAPI/REST).

---

## 4.3 Self-Hosted Agent Requirements

Install only the binaries for the scanners you enable:
- `semgrep`, `sonar-scanner` (SAST)
- `dependency-check.sh`, `grype` (SCA)
- `syft` (SBOM)
- `docker` (required for `ghcr.io/zaproxy/zaproxy:stable` OWASP ZAP DAST)
- `tflint`, `trivy`, `checkov`, `gitleaks`, `trufflehog`
