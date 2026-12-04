# LedgerAccountsFilterType

Filter by account type. Supported only on a subset of connectors (e.g. QuickBooks, Intuit Enterprise Suite); connectors that do not support it reject `filter[type]` with a `400 UnsupportedFiltersError`. Returns only accounts whose `type` equals the value, so a type the connector never returns yields an empty list.

## Example Usage

```go
import (
	"github.com/apideck-libraries/sdk-go/models/components"
)

value := components.LedgerAccountsFilterTypeAccountsPayable

// Open enum: custom values can be created with a direct type cast
custom := components.LedgerAccountsFilterType("custom_value")
```


## Values

| Name                                          | Value                                         |
| --------------------------------------------- | --------------------------------------------- |
| `LedgerAccountsFilterTypeAccountsPayable`     | accounts_payable                              |
| `LedgerAccountsFilterTypeAccountsReceivable`  | accounts_receivable                           |
| `LedgerAccountsFilterTypeBalancesheet`        | balancesheet                                  |
| `LedgerAccountsFilterTypeBank`                | bank                                          |
| `LedgerAccountsFilterTypeCostsOfSales`        | costs_of_sales                                |
| `LedgerAccountsFilterTypeCreditCard`          | credit_card                                   |
| `LedgerAccountsFilterTypeCurrentAsset`        | current_asset                                 |
| `LedgerAccountsFilterTypeCurrentLiability`    | current_liability                             |
| `LedgerAccountsFilterTypeEquity`              | equity                                        |
| `LedgerAccountsFilterTypeExpense`             | expense                                       |
| `LedgerAccountsFilterTypeFixedAsset`          | fixed_asset                                   |
| `LedgerAccountsFilterTypeNonCurrentAsset`     | non_current_asset                             |
| `LedgerAccountsFilterTypeNonCurrentLiability` | non_current_liability                         |
| `LedgerAccountsFilterTypeOtherAsset`          | other_asset                                   |
| `LedgerAccountsFilterTypeOtherExpense`        | other_expense                                 |
| `LedgerAccountsFilterTypeOtherIncome`         | other_income                                  |
| `LedgerAccountsFilterTypeOtherLiability`      | other_liability                               |
| `LedgerAccountsFilterTypeRevenue`             | revenue                                       |
| `LedgerAccountsFilterTypeSales`               | sales                                         |
| `LedgerAccountsFilterTypeOther`               | other                                         |