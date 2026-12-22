# Common Tasks (`common/tasks/`)

| Template | Purpose | Key Parameters |
|---|---|---|
| [`manual-approval.yml`](manual-approval.yml) | Runs `ManualValidation@1` | `notifyUsers`, `approvers`, `allowApproversToApproveTheirOwnRuns`, `instructions`, `onTimeout` |

> **Important**: `ManualValidation@1` must run inside a job with `pool: server`.
