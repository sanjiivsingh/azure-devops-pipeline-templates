# Common Stages (`common/stages/`)

| Template | Purpose | Key Parameters |
|---|---|---|
| [`manual-approval.yml`](manual-approval.yml) | Human approval gate stage (`pool: server`) | `stageName`, `stageDisplayName`, `dependsOn`, `condition`, `jobName`, `timeoutInMinutes`, `notifyUsers`, `approvers`, `allowApproversToApproveTheirOwnRuns`, `instructions`, `onTimeout` |
