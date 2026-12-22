# Queue-Time Parameters Example (`examples/queue-time-parameters/`)

Demonstrates exposing **top-level `parameters:`** in Azure DevOps so users can select which security scans to run and which environment to target directly in the **"Run pipeline"** UI.

## Why Use Queue-Time Parameters?

- Template parameters (`${{ if ... }}`) are evaluated at compile time. Exposing them as root pipeline `parameters:` gives operators interactive **checkboxes** (`runTflint`, `runTrivy`, `runCheckov`, `runGitleaks`, `applyChanges`, `useEntraIdForBackend`) and a **dropdown** (`targetEnvironment`: `dev` | `staging` | `prod`).

## How It Works

1. If all four scan checkboxes are unchecked, `scan.yml` omits the `SecurityScan` stage completely and `plan.yml` automatically sets `dependsOn: []` so the pipeline does not block.
2. `apply.yml` is only emitted when `applyChanges` is checked (`true`).
3. `targetEnvironment` dynamically wires `workingDirectory`, `serviceConnection`, `backendKey`, `planArtifactName`, and `environment`.
