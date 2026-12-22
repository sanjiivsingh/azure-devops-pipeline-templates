# Common Jobs (`common/jobs/`)

| Template | Purpose | Key Parameters |
|---|---|---|
| [`manual-approval.yml`](manual-approval.yml) | Server job (`pool: server`) wrapping `ManualValidation@1` | `jobName`, `displayName`, `dependsOn`, `condition`, `timeoutInMinutes`, `notifyUsers`, `approvers`, `allowApproversToApproveTheirOwnRuns`, `instructions`, `onTimeout` |
