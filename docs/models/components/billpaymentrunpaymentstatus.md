# BillPaymentRunPaymentStatus

Status of payment

## Example Usage

```go
import (
	"github.com/apideck-libraries/sdk-go/models/components"
)

value := components.BillPaymentRunPaymentStatusDraft

// Open enum: custom values can be created with a direct type cast
custom := components.BillPaymentRunPaymentStatus("custom_value")
```


## Values

| Name                                    | Value                                   |
| --------------------------------------- | --------------------------------------- |
| `BillPaymentRunPaymentStatusDraft`      | draft                                   |
| `BillPaymentRunPaymentStatusAuthorised` | authorised                              |
| `BillPaymentRunPaymentStatusRejected`   | rejected                                |
| `BillPaymentRunPaymentStatusPaid`       | paid                                    |
| `BillPaymentRunPaymentStatusVoided`     | voided                                  |
| `BillPaymentRunPaymentStatusDeleted`    | deleted                                 |