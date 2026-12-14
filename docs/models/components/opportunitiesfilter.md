# OpportunitiesFilter


## Fields

| Field                                      | Type                                       | Required                                   | Description                                | Example                                    |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `Title`                                    | `*string`                                  | :heavy_minus_sign:                         | Title of the opportunity to filter on      | Tesla deal                                 |
| `Status`                                   | `*string`                                  | :heavy_minus_sign:                         | Status to filter on                        | Completed                                  |
| `StatusID`                                 | `*string`                                  | :heavy_minus_sign:                         | Status ID to filter on                     | 1234                                       |
| `MonetaryAmount`                           | `*float64`                                 | :heavy_minus_sign:                         | Monetary amount to filter on               | 75000                                      |
| `WinProbability`                           | `*float64`                                 | :heavy_minus_sign:                         | Win probability to filter on               | 50                                         |
| `CompanyID`                                | `*string`                                  | :heavy_minus_sign:                         | Company ID to filter on                    | 1234                                       |
| `OwnerID`                                  | `*string`                                  | :heavy_minus_sign:                         | Owner ID to filter on                      | 1234                                       |
| `PrimaryContactID`                         | `*string`                                  | :heavy_minus_sign:                         | Primary contact ID to filter on            | 1234                                       |
| `UpdatedSince`                             | [*time.Time](https://pkg.go.dev/time#Time) | :heavy_minus_sign:                         | N/A                                        | 2020-09-30T07:43:32.000Z                   |