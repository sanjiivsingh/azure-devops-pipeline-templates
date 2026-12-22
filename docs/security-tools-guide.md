# Security Tools: Terminology, Know-Hows & Whys

A concise guide explaining common **DevSecOps terminology**, **what** each open-source security tool in this repository does, **why** you would choose it, and **how** to enable it in your pipelines.

---

## 0. Key Security & Quality Terminology

| Term | Plain-English Meaning | Example | Caught By |
|---|---|---|---|
| **Vulnerability** | A security flaw in code or a third-party library that an attacker can exploit (often tracked as a **CVE**). | SQL injection, outdated `lodash` or `log4j` package | Semgrep, SonarQube, Trivy, Dependency-Check, Grype, OWASP ZAP |
| **Misconfiguration** | An insecure cloud or infrastructure setting rather than a code bug. | Publicly open Azure Storage Account, unencrypted disk, `0.0.0.0/0` NSG rule | Trivy, Checkov |
| **Code Smell** | Code that works today but is hard to read, maintain, or extend (technical debt—not necessarily a security bug). | Duplicated logic, overly complex functions, unused variables | SonarQube |
| **Bug (Static Analysis)** | A coding mistake that is likely to cause wrong behavior or a runtime crash. | Null pointer dereference, unclosed file/DB connection | SonarQube, Semgrep |
| **Linting** | Automated style, syntax, and best-practice checking for code or IaC. | Invalid Azure VM size in `.tf`, inconsistent formatting, unused imports | `terraform fmt`, TFLint, ESLint/Ruff |
| **Secret / Credential Leak** | Passwords, API keys, SAS tokens, or private keys hardcoded in source files. | `AZURE_CLIENT_SECRET="..."` committed in `.tfvars` or `.env` | Gitleaks, TruffleHog |
| **SAST** *(Static Application Security Testing)* | "White-box" scanning of source code **without running it**. | Detecting XSS or hardcoded crypto keys in `.cs` / `.js` / `.py` | Semgrep, SonarQube |
| **SCA** *(Software Composition Analysis)* | Scanning third-party packages/dependencies for known CVEs and license risks. | Checking `package-lock.json`, `requirements.txt`, or `.csproj` | OWASP Dependency-Check, Grype, Trivy |
| **DAST** *(Dynamic Application Security Testing)* | "Black-box" testing of a **live running application** over HTTP/HTTPS. | Missing security headers, CORS misconfigs, active auth/injection flaws | OWASP ZAP |
| **SBOM** *(Software Bill of Materials)* | A machine-readable inventory (CycloneDX / SPDX) of every library inside your app or container. | Knowing immediately which deployed apps contain a newly announced zero-day | Syft |
| **CVSS** *(Common Vulnerability Scoring System)* | A 0–10 severity score for vulnerabilities (`7.0+` = High, `9.0+` = Critical). | Blocking builds when `failOnCvss: '7'` | OWASP Dependency-Check |
| **Quality Gate** | A pass/fail policy check (e.g., "0 Critical vulnerabilities and >80% test coverage") before merge or release. | Blocking PR merge or Prod deploy on failed gate | SonarQube |
| **False Positive vs. Verified Finding** | A **false positive** is a harmless pattern flagged by mistake; a **verified finding** is confirmed exploitable/live. | TruffleHog testing if a found API key is still active | TruffleHog (`--only-verified`) |
| **Shift-Left Security** | Running security checks early (PR / CI) rather than waiting until production or post-release audits. | Blocking insecure Terraform in PR Validation before `apply` | PR Validation pipelines |

---

## 1. Infrastructure as Code (IaC) & Linting

### TFLint
- **What it is**: A pluggable Terraform linter (`tflint`) that checks HCL syntax, deprecated syntax, unused declarations, and cloud-provider-specific resource rules (e.g., invalid Azure VM sizes or regions).
- **Why use it**: `terraform validate` only checks core syntax and types; TFLint catches provider-level mistakes *before* `terraform plan` or `apply` fails against Azure APIs.
- **How to use**: Enabled by default in [`infrastructure/stages/scan.yml`](../infrastructure/stages/scan.yml) (`runTflint: true`, `tflintFailOnIssues: false`). Requires outbound network access for `tflint --init` on the first run.

### Trivy (IaC, Filesystem & Container Image)
- **What it is**: Aqua Security's all-in-one open-source vulnerability and misconfiguration scanner (`trivy config`, `trivy fs`, `trivy image`).
- **Why use it**: Single fast binary covering Terraform misconfigurations, OS/app dependency CVEs, and Docker container images with low false-positive noise.
- **How to use**:
  - **Infra**: `runTrivy: true`, `trivySeverity: 'HIGH,CRITICAL'`, `trivyFailOnIssues: false` in [`infrastructure/stages/scan.yml`](../infrastructure/stages/scan.yml).
  - **App FS**: `runTrivy: true` in [`application/stages/ci.yml`](../application/stages/ci.yml).
  - **Docker Image**: `scanImage: true` in [`application/tasks/docker-build-push.yml`](../application/tasks/docker-build-push.yml).

### Checkov
- **What it is**: Bridgecrew/Prisma Cloud's static analysis tool (`checkov`) for IaC security and compliance (CIS, HIPAA, PCI-DSS, Azure Security Benchmarks).
- **Why use it**: Provides deep, numbered policy checks (`CKV_AZURE_*`) ideal for governance/audit teams and selective policy suppression (`--skip-check`).
- **How to use**: Set `runCheckov: true` in [`infrastructure/stages/scan.yml`](../infrastructure/stages/scan.yml). Use `checkovSkipChecks: 'CKV_AZURE_1,CKV_AZURE_2'` to suppress accepted risks.

---

## 2. Static Application Security Testing (SAST) & Code Quality

### Semgrep
- **What it is**: A fast, rule-based SAST scanner (`semgrep`) supporting 30+ languages (`.NET`, `Node.js`, `Python`, `Go`, `Java`, `Terraform`, `Docker`, `Kubernetes`).
- **Why use it**: Catches OWASP Top 10 code flaws (SQL injection, XSS, insecure deserialization, hardcoded crypto) in seconds using community rulesets (`auto` or `p/terraform`) without needing a central server.
- **How to use**: Set `runSemgrep: true` (and `semgrepConfig: 'auto'` for apps or `'p/terraform'` for infra). Template: [`common/tasks/security-semgrep.yml`](../common/tasks/security-semgrep.yml).

### SonarQube (Community Edition)
- **What it is**: A continuous code quality and SAST platform (`sonar-scanner` CLI or Azure DevOps extension) that tracks bugs, vulnerabilities, code smells, and test coverage over time.
- **Why use it**: Unlike stateless CLI scanners, SonarQube gives teams a central dashboard, historical trend tracking, and enforceable **Quality Gates** before merging or releasing.
- **How to use**: Set `runSonarQube: true` with either `sonarMode: 'cli'` (`sonarHostUrl` + `sonarToken`) or `sonarMode: 'extension'` (`sonarQubeServiceConnection`), plus `sonarWaitForQualityGate: true` to block on failed gates. Template: [`common/tasks/security-sonarqube.yml`](../common/tasks/security-sonarqube.yml).

---

## 3. Secret Detection

### Gitleaks
- **What it is**: A lightweight, regex- and entropy-based secret scanner (`gitleaks`) that detects API keys, tokens, passwords, and private keys in source files.
- **Why use it**: Very fast for PR validation—stops developers from accidentally committing Azure client secrets, SAS tokens, or `.tfvars` credentials.
- **How to use**: Enabled by default in App CI (`runGitleaks: true`); opt-in for Infra (`runGitleaks: true`). Template: [`infrastructure/tasks/terraform-gitleaks.yml`](../infrastructure/tasks/terraform-gitleaks.yml) / [`application/tasks/security-scan.yml`](../application/tasks/security-scan.yml).

### TruffleHog
- **What it is**: An open-source secret scanner (`trufflehog`) that can verify whether discovered credentials are **live/active** against provider APIs (`--only-verified`).
- **Why use it**: Dramatically reduces alert fatigue compared to regex-only scanners by prioritizing real, active leaked credentials.
- **How to use**: Set `runTrufflehog: true` (and `trufflehogOnlyVerified: true` to fail only on live secrets). Template: [`common/tasks/security-trufflehog.yml`](../common/tasks/security-trufflehog.yml).

---

## 4. Software Composition Analysis (SCA) & SBOM

### OWASP Dependency-Check
- **What it is**: The official OWASP SCA tool (`dependency-check.sh`) that inspects project dependencies against the NVD (National Vulnerability Database).
- **Why use it**: Standard compliance requirement for enterprise `.NET`, `Node.js`, `Python`, and `Java` applications to block builds with CVEs above a CVSS threshold.
- **How to use**: Set `runDependencyCheck: true`, `dependencyCheckFailOnIssues: true`, and `dependencyCheckFailCvss: '7'` (blocks High/Critical CVEs). Template: [`common/tasks/security-owasp-dependency-check.yml`](../common/tasks/security-owasp-dependency-check.yml).

### Grype
- **What it is**: Anchore's fast, open-source vulnerability scanner (`grype`) for filesystems (`dir:`), container images (`docker:`), and SBOMs (`sbom:`).
- **Why use it**: Faster and lighter than NVD-based scanners; pairs directly with Syft SBOMs for rapid CI feedback.
- **How to use**: Set `runGrype: true`, `grypeFailOnIssues: true`, `grypeFailOnSeverity: 'high'`. Template: [`common/tasks/security-grype.yml`](../common/tasks/security-grype.yml).

### Syft (SBOM)
- **What it is**: Anchore's open-source SBOM generator (`syft`) producing **CycloneDX** or **SPDX** JSON inventories of all packages and libraries.
- **Why use it**: Required for modern supply-chain security (EO 14028, NTIA, CRA)—lets you know *immediately* if a newly disclosed zero-day (like Log4j) exists in any deployed artifact without re-running builds.
- **How to use**: Set `runSbom: true` and `sbomFormat: 'cyclonedx-json'` (or `'spdx-json'`). Template: [`common/tasks/security-sbom-syft.yml`](../common/tasks/security-sbom-syft.yml).

---

## 5. Dynamic Application Security Testing (DAST)

### OWASP ZAP (Zed Attack Proxy)
- **What it is**: The world's most widely used open-source DAST scanner (`ghcr.io/zaproxy/zaproxy:stable`), running automated black-box attacks against a **live running URL**.
- **Why use it**: SAST and SCA inspect source code; ZAP tests the **running application** after deployment to `dev` or `staging` to find runtime issues (missing security headers, CORS misconfigs, auth/session flaws, active XSS/SQLi).
- **How to use**: In [`application/stages/cd.yml`](../application/stages/cd.yml) or [`application/stages/deploy-environments.yml`](../application/stages/deploy-environments.yml), set `runZapDast: true`, `zapTargetUrl: 'https://your-dev-app.azurewebsites.net'`, and `zapScanType: 'baseline'` (`'api'` for OpenAPI/REST, `'full'` for deep active scans). Template: [`common/tasks/security-owasp-zap.yml`](../common/tasks/security-owasp-zap.yml).
