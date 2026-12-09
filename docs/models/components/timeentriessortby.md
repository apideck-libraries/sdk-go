# TimeEntriesSortBy

The field on which to sort the Time Entries

## Example Usage

```go
import (
	"github.com/apideck-libraries/sdk-go/models/components"
)

value := components.TimeEntriesSortByTransactionDate

// Open enum: custom values can be created with a direct type cast
custom := components.TimeEntriesSortBy("custom_value")
```


## Values

| Name                               | Value                              |
| ---------------------------------- | ---------------------------------- |
| `TimeEntriesSortByTransactionDate` | transaction_date                   |
| `TimeEntriesSortByUpdatedAt`       | updated_at                         |
| `TimeEntriesSortByCreatedAt`       | created_at                         |