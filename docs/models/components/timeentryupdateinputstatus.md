# TimeEntryUpdateInputStatus

Approval and posting status of the time entry, for systems with a time approval flow. `posted` means the accounting system has posted the time to its ledger or journals. Approved and posted time usually can no longer be changed. Most systems set the status through their own approval flow; whether it can be written depends on the connector.

## Example Usage

```go
import (
	"github.com/apideck-libraries/sdk-go/models/components"
)

value := components.TimeEntryUpdateInputStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := components.TimeEntryUpdateInputStatus("custom_value")
```


## Values

| Name                                        | Value                                       |
| ------------------------------------------- | ------------------------------------------- |
| `TimeEntryUpdateInputStatusDraft`           | draft                                       |
| `TimeEntryUpdateInputStatusPendingApproval` | pending_approval                            |
| `TimeEntryUpdateInputStatusApproved`        | approved                                    |
| `TimeEntryUpdateInputStatusRejected`        | rejected                                    |
| `TimeEntryUpdateInputStatusPosted`          | posted                                      |
| `TimeEntryUpdateInputStatusOther`           | other                                       |