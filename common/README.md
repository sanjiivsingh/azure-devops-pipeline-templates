# Common Cross-Cutting Templates (`common/`)

Shared Azure DevOps YAML templates used by **both** `infrastructure/` and `application/` pipelines:

- [`tasks/manual-approval.yml`](tasks/README.md) — `ManualValidation@1` approval step
- [`jobs/manual-approval.yml`](jobs/README.md) — `pool: server` approval job
- [`stages/manual-approval.yml`](stages/README.md) — End-to-end approval stage

## Why `common/`?
Approval gates are identical whether you are approving a Terraform `Apply` or an Application `Deploy`. Centralizing them in `common/` avoids duplication and keeps `infrastructure/` and `application/` decoupled.
