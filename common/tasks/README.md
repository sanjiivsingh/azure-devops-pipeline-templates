# Common Tasks (`common/tasks/`)

Shared tasks used across both `infrastructure/` and `application/` pipelines, including **OWASP DevSecOps** security scanners and human approval gates.

| Template | Category | Purpose | Key Parameters |
|---|---|---|---|
| [`manual-approval.yml`](manual-approval.yml) | Governance | Runs `ManualValidation@1` (requires `pool: server`) | `notifyUsers`, `approvers`, `allowApproversToApproveTheirOwnRuns`, `instructions`, `onTimeout` |
| [`security-semgrep.yml`](security-semgrep.yml) | SAST | Multi-language & IaC static analysis via Semgrep | `workingDirectory`, `config`, `failOnIssues`, `severity`, `additionalOptions` |
| [`security-owasp-dependency-check.yml`](security-owasp-dependency-check.yml) | SCA | Dependency vulnerability scan via OWASP Dependency-Check | `projectName`, `scanPath`, `failOnIssues`, `failOnCvss`, `formats` |
| [`security-sbom-syft.yml`](security-sbom-syft.yml) | SBOM | Generates CycloneDX / SPDX SBOM via Syft | `target`, `outputFormat`, `reportDirectory`, `outputFileName` |
| [`security-owasp-zap.yml`](security-owasp-zap.yml) | DAST | Dynamic web/API scan via OWASP ZAP (`baseline` \| `full` \| `api`) | `targetUrl`, `scanType`, `failOnIssues`, `zapImage`, `additionalOptions` |
| [`security-sonarqube.yml`](security-sonarqube.yml) | SAST / Code Quality | SonarQube analysis (`cli` or `extension` mode) | `mode`, `sonarHostUrl`, `sonarToken`, `projectKey`, `sonarQubeServiceConnection`, `waitForQualityGate` |
| [`security-grype.yml`](security-grype.yml) | SCA | Anchore Grype vulnerability scan (`dir:`, `sbom:`, `docker:`) | `target`, `failOnIssues`, `failOnSeverity`, `additionalOptions` |
| [`security-trufflehog.yml`](security-trufflehog.yml) | Secrets | TruffleHog secret detection (`--only-verified` option) | `workingDirectory`, `failOnIssues`, `onlyVerified`, `additionalOptions` |
