# Infrastructure On-Demand CD Release Example (`examples/infra/cd-release/`)

Dedicated deployment pipeline for promoting or hotfixing a single Terraform environment (`dev`, `staging`, or `prod`) selected at queue time.

## Why Use This Pattern?
- Separates day-to-day PR validation from controlled environment releases.
- Pairs cleanly with per-environment Variable Groups (`vg-infra-dev`, `vg-infra-staging`, `vg-infra-prod`).
