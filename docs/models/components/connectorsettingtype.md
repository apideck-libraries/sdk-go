# ConnectorSettingType

The type of the setting. `copy` displays a server-derived value with a copy affordance and `info` displays guidance only. Neither accepts input.

## Example Usage

```go
import (
	"github.com/apideck-libraries/sdk-go/models/components"
)

value := components.ConnectorSettingTypeText
```


## Values

| Name                                 | Value                                |
| ------------------------------------ | ------------------------------------ |
| `ConnectorSettingTypeText`           | text                                 |
| `ConnectorSettingTypeCheckbox`       | checkbox                             |
| `ConnectorSettingTypeTel`            | tel                                  |
| `ConnectorSettingTypeEmail`          | email                                |
| `ConnectorSettingTypeURL`            | url                                  |
| `ConnectorSettingTypeTextarea`       | textarea                             |
| `ConnectorSettingTypeSelect`         | select                               |
| `ConnectorSettingTypeFilteredSelect` | filtered-select                      |
| `ConnectorSettingTypeMultiSelect`    | multi-select                         |
| `ConnectorSettingTypeDatetime`       | datetime                             |
| `ConnectorSettingTypeDate`           | date                                 |
| `ConnectorSettingTypeTime`           | time                                 |
| `ConnectorSettingTypeNumber`         | number                               |
| `ConnectorSettingTypePassword`       | password                             |
| `ConnectorSettingTypeCopy`           | copy                                 |
| `ConnectorSettingTypeInfo`           | info                                 |