# ConsumerScope

Which consumers the webhook receives events for. `all`: every consumer. `included`: only the consumers linked to the webhook (see `/webhook/webhooks/{id}/consumers`); with no linked consumers, the webhook receives no events. `excluded`: every consumer except the linked ones; with no linked consumers, the webhook receives the events of every consumer. `included` and `excluded` are available on Enterprise plans.

## Example Usage

```go
import (
	"github.com/apideck-libraries/sdk-go/models/components"
)

value := components.ConsumerScopeAll

// Open enum: custom values can be created with a direct type cast
custom := components.ConsumerScope("custom_value")
```


## Values

| Name                    | Value                   |
| ----------------------- | ----------------------- |
| `ConsumerScopeAll`      | all                     |
| `ConsumerScopeIncluded` | included                |
| `ConsumerScopeExcluded` | excluded                |