# LeadsFilter


## Fields

| Field                                      | Type                                       | Required                                   | Description                                | Example                                    |
| ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ | ------------------------------------------ |
| `Name`                                     | `*string`                                  | :heavy_minus_sign:                         | Name of the lead to filter on              | Elon Musk                                  |
| `FirstName`                                | `*string`                                  | :heavy_minus_sign:                         | First name of the lead to filter on        | Elon                                       |
| `LastName`                                 | `*string`                                  | :heavy_minus_sign:                         | Last name of the lead to filter on         | Musk                                       |
| `Email`                                    | `*string`                                  | :heavy_minus_sign:                         | E-mail of the lead to filter on            | elon@tesla.com                             |
| `PhoneNumber`                              | `*string`                                  | :heavy_minus_sign:                         | Phone number of the lead to filter on      | 1234567890                                 |
| `UpdatedSince`                             | [*time.Time](https://pkg.go.dev/time#Time) | :heavy_minus_sign:                         | N/A                                        | 2020-09-30T07:43:32.000Z                   |