# Accounting.TimeEntries

## Overview

### Available Operations

* [List](#list) - List Time Entries
* [Create](#create) - Create Time Entry
* [Get](#get) - Get Time Entry
* [Update](#update) - Update Time Entry
* [Delete](#delete) - Delete Time Entry

## List

List Time Entries

### Example Usage

<!-- UsageSnippet language="go" operationID="accounting.timeEntriesAll" method="get" path="/accounting/time-entries" -->
```go
package main

import(
	"context"
	"os"
	sdkgo "github.com/apideck-libraries/sdk-go"
	"github.com/apideck-libraries/sdk-go/types"
	"github.com/apideck-libraries/sdk-go/models/components"
	"github.com/apideck-libraries/sdk-go/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := sdkgo.New(
        sdkgo.WithConsumerID("test-consumer"),
        sdkgo.WithAppID("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX"),
        sdkgo.WithSecurity(os.Getenv("APIDECK_API_KEY")),
    )

    res, err := s.Accounting.TimeEntries.List(ctx, operations.AccountingTimeEntriesAllRequest{
        ServiceID: sdkgo.Pointer("salesforce"),
        CompanyID: sdkgo.Pointer("12345"),
        Fields: sdkgo.Pointer("id,updated_at"),
        Filter: &components.TimeEntriesFilter{
            UpdatedSince: types.MustNewTimeFromString("2026-09-01T07:43:32.000Z"),
            StartDate: types.MustNewDateFromString("2026-09-01"),
            EndDate: types.MustNewDateFromString("2026-09-30"),
            ProjectID: sdkgo.Pointer("123456"),
        },
        Sort: &components.TimeEntriesSort{
            By: components.TimeEntriesSortByTransactionDate.ToPointer(),
            Direction: components.SortDirectionDesc.ToPointer(),
        },
        PassThrough: map[string]any{
            "search": "San Francisco",
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.GetTimeEntriesResponse != nil {
        for {
            // handle items

            res, err = res.Next()

            if err != nil {
                // handle error
            }

            if res == nil {
                break
            }
        }
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.AccountingTimeEntriesAllRequest](../../models/operations/accountingtimeentriesallrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../models/operations/option.md)                                                 | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.AccountingTimeEntriesAllResponse](../../models/operations/accountingtimeentriesallresponse.md), error**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| apierrors.BadRequestResponse       | 400                                | application/json                   |
| apierrors.UnauthorizedResponse     | 401                                | application/json                   |
| apierrors.PaymentRequiredResponse  | 402                                | application/json                   |
| apierrors.NotFoundResponse         | 404                                | application/json                   |
| apierrors.MethodNotAllowedResponse | 405                                | application/json                   |
| apierrors.UnprocessableResponse    | 422                                | application/json                   |
| apierrors.APIError                 | 4XX, 5XX                           | \*/\*                              |

## Create

Create Time Entry

### Example Usage

<!-- UsageSnippet language="go" operationID="accounting.timeEntriesAdd" method="post" path="/accounting/time-entries" -->
```go
package main

import(
	"context"
	"os"
	sdkgo "github.com/apideck-libraries/sdk-go"
	"github.com/apideck-libraries/sdk-go/models/components"
	"github.com/apideck-libraries/sdk-go/types"
	"github.com/apideck-libraries/sdk-go/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := sdkgo.New(
        sdkgo.WithConsumerID("test-consumer"),
        sdkgo.WithAppID("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX"),
        sdkgo.WithSecurity(os.Getenv("APIDECK_API_KEY")),
    )

    res, err := s.Accounting.TimeEntries.Create(ctx, operations.AccountingTimeEntriesAddRequest{
        ServiceID: sdkgo.Pointer("salesforce"),
        TimeEntry: components.TimeEntryInput{
            Employee: &components.LinkedEmployee{
                ID: sdkgo.Pointer("12345"),
                DisplayID: sdkgo.Pointer("EH"),
                DisplayName: sdkgo.Pointer("Ester Henderson"),
            },
            Supplier: &components.LinkedSupplierInput{
                ID: sdkgo.Pointer("12345"),
                DisplayName: sdkgo.Pointer("Windsurf Shop"),
                Address: &components.Address{
                    ID: sdkgo.Pointer("123"),
                    Type: components.TypePrimary.ToPointer(),
                    String: sdkgo.Pointer("25 Spring Street, Blackburn, VIC 3130"),
                    Name: sdkgo.Pointer("HQ US"),
                    Line1: sdkgo.Pointer("Main street"),
                    Line2: sdkgo.Pointer("apt #"),
                    Line3: sdkgo.Pointer("Suite #"),
                    Line4: sdkgo.Pointer("delivery instructions"),
                    Line5: sdkgo.Pointer("Attention: Finance Dept"),
                    StreetNumber: sdkgo.Pointer("25"),
                    City: sdkgo.Pointer("San Francisco"),
                    State: sdkgo.Pointer("CA"),
                    PostalCode: sdkgo.Pointer("94104"),
                    Country: sdkgo.Pointer("US"),
                    Latitude: sdkgo.Pointer("40.759211"),
                    Longitude: sdkgo.Pointer("-73.984638"),
                    County: sdkgo.Pointer("Santa Clara"),
                    ContactName: sdkgo.Pointer("Elon Musk"),
                    Salutation: sdkgo.Pointer("Mr"),
                    PhoneNumber: sdkgo.Pointer("111-111-1111"),
                    Fax: sdkgo.Pointer("122-111-1111"),
                    Email: sdkgo.Pointer("elon@musk.com"),
                    Website: sdkgo.Pointer("https://elonmusk.com"),
                    Notes: sdkgo.Pointer("Address notes or delivery instructions."),
                    RowVersion: sdkgo.Pointer("1-12345"),
                },
            },
            UserID: sdkgo.Pointer("740add2a-a703-4b8a-a670-1093919c2040"),
            TransactionDate: types.MustNewTimeFromString("2021-05-01T12:00:00.000Z"),
            StartTime: types.MustNewTimeFromString("2026-09-01T09:00:00.000Z"),
            EndTime: types.MustNewTimeFromString("2026-09-01T13:30:00.000Z"),
            Hours: 4.75,
            Customer: &components.LinkedCustomerInput{
                ID: sdkgo.Pointer("12345"),
                DisplayName: sdkgo.Pointer("Windsurf Shop"),
                Email: sdkgo.Pointer("boring@boring.com"),
            },
            ProjectID: sdkgo.Pointer("12345"),
            TaskID: sdkgo.Pointer("7be77337-feec-4458-bb1b-dbaa5a4aafce"),
            Item: &components.LinkedInvoiceItem{
                ID: sdkgo.Pointer("12344"),
                Code: sdkgo.Pointer("120-C"),
                Name: sdkgo.Pointer("Model Y"),
            },
            Rebilling: &components.Rebilling{
                Rebillable: sdkgo.Pointer(true),
                RebillStatus: components.RebillStatusBilled.ToPointer(),
                LinkedTransactionID: sdkgo.Pointer("txn_abc123"),
                LinkedTransactionLineID: sdkgo.Pointer("line_xyz789"),
            },
            HourlyRate: sdkgo.Pointer[float64](75.0),
            CostRate: sdkgo.Pointer[float64](35.0),
            Description: sdkgo.Pointer("Roof tear-off and underlayment"),
            Status: components.TimeEntryStatusApproved.ToPointer(),
            DepartmentID: sdkgo.Pointer("12345"),
            LocationID: sdkgo.Pointer("12345"),
            CompanyID: sdkgo.Pointer("12345"),
            TrackingCategories: []*components.LinkedTrackingCategory{
                &components.LinkedTrackingCategory{
                    ID: sdkgo.Pointer("123456"),
                    Code: sdkgo.Pointer("100"),
                    Name: sdkgo.Pointer("New York"),
                    ParentID: sdkgo.Pointer("123456"),
                    ParentName: sdkgo.Pointer("New York"),
                },
            },
            CustomFields: []components.CustomField{
                components.CreateCustomFieldCustomField1(
                    components.CustomField1{
                        ID: sdkgo.Pointer("2389328923893298"),
                        Name: sdkgo.Pointer("employee_level"),
                        RefName: sdkgo.Pointer("Marketing"),
                        Description: sdkgo.Pointer("Employee Level"),
                        Value: sdkgo.Pointer(components.CreateCustomField1ValueStr(
                            "Uses Salesforce and Marketo",
                        )),
                    },
                ),
            },
            RowVersion: sdkgo.Pointer("1-12345"),
            PassThrough: []components.PassThroughBody{
                components.PassThroughBody{
                    ServiceID: "<id>",
                    ExtendPaths: []components.ExtendPaths{
                        components.ExtendPaths{
                            Path: "$.nested.property",
                            Value: map[string]any{
                                "TaxClassificationRef": map[string]any{
                                    "value": "EUC-99990201-V1-00020000",
                                },
                            },
                        },
                    },
                },
            },
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.CreateTimeEntryResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.AccountingTimeEntriesAddRequest](../../models/operations/accountingtimeentriesaddrequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../models/operations/option.md)                                                 | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.AccountingTimeEntriesAddResponse](../../models/operations/accountingtimeentriesaddresponse.md), error**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| apierrors.BadRequestResponse       | 400                                | application/json                   |
| apierrors.UnauthorizedResponse     | 401                                | application/json                   |
| apierrors.PaymentRequiredResponse  | 402                                | application/json                   |
| apierrors.NotFoundResponse         | 404                                | application/json                   |
| apierrors.MethodNotAllowedResponse | 405                                | application/json                   |
| apierrors.UnprocessableResponse    | 422                                | application/json                   |
| apierrors.APIError                 | 4XX, 5XX                           | \*/\*                              |

## Get

Get Time Entry

### Example Usage

<!-- UsageSnippet language="go" operationID="accounting.timeEntriesOne" method="get" path="/accounting/time-entries/{id}" -->
```go
package main

import(
	"context"
	"os"
	sdkgo "github.com/apideck-libraries/sdk-go"
	"github.com/apideck-libraries/sdk-go/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := sdkgo.New(
        sdkgo.WithConsumerID("test-consumer"),
        sdkgo.WithAppID("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX"),
        sdkgo.WithSecurity(os.Getenv("APIDECK_API_KEY")),
    )

    res, err := s.Accounting.TimeEntries.Get(ctx, operations.AccountingTimeEntriesOneRequest{
        ID: "<id>",
        ServiceID: sdkgo.Pointer("salesforce"),
        Fields: sdkgo.Pointer("id,updated_at"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.GetTimeEntryResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                    | [context.Context](https://pkg.go.dev/context#Context)                                                    | :heavy_check_mark:                                                                                       | The context to use for the request.                                                                      |
| `request`                                                                                                | [operations.AccountingTimeEntriesOneRequest](../../models/operations/accountingtimeentriesonerequest.md) | :heavy_check_mark:                                                                                       | The request object to use for the request.                                                               |
| `opts`                                                                                                   | [][operations.Option](../../models/operations/option.md)                                                 | :heavy_minus_sign:                                                                                       | The options for this request.                                                                            |

### Response

**[*operations.AccountingTimeEntriesOneResponse](../../models/operations/accountingtimeentriesoneresponse.md), error**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| apierrors.BadRequestResponse       | 400                                | application/json                   |
| apierrors.UnauthorizedResponse     | 401                                | application/json                   |
| apierrors.PaymentRequiredResponse  | 402                                | application/json                   |
| apierrors.NotFoundResponse         | 404                                | application/json                   |
| apierrors.MethodNotAllowedResponse | 405                                | application/json                   |
| apierrors.UnprocessableResponse    | 422                                | application/json                   |
| apierrors.APIError                 | 4XX, 5XX                           | \*/\*                              |

## Update

Update Time Entry

### Example Usage

<!-- UsageSnippet language="go" operationID="accounting.timeEntriesUpdate" method="patch" path="/accounting/time-entries/{id}" -->
```go
package main

import(
	"context"
	"os"
	sdkgo "github.com/apideck-libraries/sdk-go"
	"github.com/apideck-libraries/sdk-go/models/components"
	"github.com/apideck-libraries/sdk-go/types"
	"github.com/apideck-libraries/sdk-go/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := sdkgo.New(
        sdkgo.WithConsumerID("test-consumer"),
        sdkgo.WithAppID("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX"),
        sdkgo.WithSecurity(os.Getenv("APIDECK_API_KEY")),
    )

    res, err := s.Accounting.TimeEntries.Update(ctx, operations.AccountingTimeEntriesUpdateRequest{
        ID: "<id>",
        ServiceID: sdkgo.Pointer("salesforce"),
        TimeEntryUpdateInput: components.TimeEntryUpdateInput{
            Employee: nil,
            Supplier: &components.LinkedSupplierInput{
                ID: sdkgo.Pointer("12345"),
                DisplayName: sdkgo.Pointer("Windsurf Shop"),
                Address: &components.Address{
                    ID: sdkgo.Pointer("123"),
                    Type: components.TypePrimary.ToPointer(),
                    String: sdkgo.Pointer("25 Spring Street, Blackburn, VIC 3130"),
                    Name: sdkgo.Pointer("HQ US"),
                    Line1: sdkgo.Pointer("Main street"),
                    Line2: sdkgo.Pointer("apt #"),
                    Line3: sdkgo.Pointer("Suite #"),
                    Line4: sdkgo.Pointer("delivery instructions"),
                    Line5: sdkgo.Pointer("Attention: Finance Dept"),
                    StreetNumber: sdkgo.Pointer("25"),
                    City: sdkgo.Pointer("San Francisco"),
                    State: sdkgo.Pointer("CA"),
                    PostalCode: sdkgo.Pointer("94104"),
                    Country: sdkgo.Pointer("US"),
                    Latitude: sdkgo.Pointer("40.759211"),
                    Longitude: sdkgo.Pointer("-73.984638"),
                    County: sdkgo.Pointer("Santa Clara"),
                    ContactName: sdkgo.Pointer("Elon Musk"),
                    Salutation: sdkgo.Pointer("Mr"),
                    PhoneNumber: sdkgo.Pointer("111-111-1111"),
                    Fax: sdkgo.Pointer("122-111-1111"),
                    Email: sdkgo.Pointer("elon@musk.com"),
                    Website: sdkgo.Pointer("https://elonmusk.com"),
                    Notes: sdkgo.Pointer("Address notes or delivery instructions."),
                    RowVersion: sdkgo.Pointer("1-12345"),
                },
            },
            UserID: sdkgo.Pointer("740add2a-a703-4b8a-a670-1093919c2040"),
            TransactionDate: types.MustNewTimeFromString("2021-05-01T12:00:00.000Z"),
            StartTime: types.MustNewTimeFromString("2026-09-01T09:00:00.000Z"),
            EndTime: types.MustNewTimeFromString("2026-09-01T13:30:00.000Z"),
            Hours: sdkgo.Pointer[float64](4.75),
            Customer: &components.LinkedCustomerInput{
                ID: sdkgo.Pointer("12345"),
                DisplayName: sdkgo.Pointer("Windsurf Shop"),
                Email: sdkgo.Pointer("boring@boring.com"),
            },
            ProjectID: sdkgo.Pointer("12345"),
            TaskID: sdkgo.Pointer("7be77337-feec-4458-bb1b-dbaa5a4aafce"),
            Item: &components.LinkedInvoiceItem{
                ID: sdkgo.Pointer("12344"),
                Code: sdkgo.Pointer("120-C"),
                Name: sdkgo.Pointer("Model Y"),
            },
            Rebilling: &components.Rebilling{
                Rebillable: sdkgo.Pointer(true),
                RebillStatus: components.RebillStatusBilled.ToPointer(),
                LinkedTransactionID: sdkgo.Pointer("txn_abc123"),
                LinkedTransactionLineID: sdkgo.Pointer("line_xyz789"),
            },
            HourlyRate: sdkgo.Pointer[float64](75.0),
            CostRate: sdkgo.Pointer[float64](35.0),
            Description: sdkgo.Pointer("Roof tear-off and underlayment"),
            Status: components.TimeEntryUpdateInputStatusApproved.ToPointer(),
            DepartmentID: sdkgo.Pointer("12345"),
            LocationID: sdkgo.Pointer("12345"),
            CompanyID: sdkgo.Pointer("12345"),
            TrackingCategories: []*components.LinkedTrackingCategory{
                &components.LinkedTrackingCategory{
                    ID: sdkgo.Pointer("123456"),
                    Code: sdkgo.Pointer("100"),
                    Name: sdkgo.Pointer("New York"),
                    ParentID: sdkgo.Pointer("123456"),
                    ParentName: sdkgo.Pointer("New York"),
                },
            },
            CustomFields: []components.CustomField{
                components.CreateCustomFieldCustomField1(
                    components.CustomField1{
                        ID: sdkgo.Pointer("2389328923893298"),
                        Name: sdkgo.Pointer("employee_level"),
                        RefName: sdkgo.Pointer("Marketing"),
                        Description: sdkgo.Pointer("Employee Level"),
                        Value: sdkgo.Pointer(components.CreateCustomField1ValueStr(
                            "Uses Salesforce and Marketo",
                        )),
                    },
                ),
            },
            RowVersion: sdkgo.Pointer("1-12345"),
            PassThrough: []components.PassThroughBody{
                components.PassThroughBody{
                    ServiceID: "<id>",
                    ExtendPaths: []components.ExtendPaths{
                        components.ExtendPaths{
                            Path: "$.nested.property",
                            Value: map[string]any{
                                "TaxClassificationRef": map[string]any{
                                    "value": "EUC-99990201-V1-00020000",
                                },
                            },
                        },
                    },
                },
            },
        },
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.UpdateTimeEntryResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `request`                                                                                                      | [operations.AccountingTimeEntriesUpdateRequest](../../models/operations/accountingtimeentriesupdaterequest.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |
| `opts`                                                                                                         | [][operations.Option](../../models/operations/option.md)                                                       | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.AccountingTimeEntriesUpdateResponse](../../models/operations/accountingtimeentriesupdateresponse.md), error**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| apierrors.BadRequestResponse       | 400                                | application/json                   |
| apierrors.UnauthorizedResponse     | 401                                | application/json                   |
| apierrors.PaymentRequiredResponse  | 402                                | application/json                   |
| apierrors.NotFoundResponse         | 404                                | application/json                   |
| apierrors.MethodNotAllowedResponse | 405                                | application/json                   |
| apierrors.UnprocessableResponse    | 422                                | application/json                   |
| apierrors.APIError                 | 4XX, 5XX                           | \*/\*                              |

## Delete

Delete Time Entry

### Example Usage

<!-- UsageSnippet language="go" operationID="accounting.timeEntriesDelete" method="delete" path="/accounting/time-entries/{id}" -->
```go
package main

import(
	"context"
	"os"
	sdkgo "github.com/apideck-libraries/sdk-go"
	"github.com/apideck-libraries/sdk-go/models/operations"
	"log"
)

func main() {
    ctx := context.Background()

    s := sdkgo.New(
        sdkgo.WithConsumerID("test-consumer"),
        sdkgo.WithAppID("dSBdXd2H6Mqwfg0atXHXYcysLJE9qyn1VwBtXHX"),
        sdkgo.WithSecurity(os.Getenv("APIDECK_API_KEY")),
    )

    res, err := s.Accounting.TimeEntries.Delete(ctx, operations.AccountingTimeEntriesDeleteRequest{
        ID: "<id>",
        ServiceID: sdkgo.Pointer("salesforce"),
    })
    if err != nil {
        log.Fatal(err)
    }
    if res.DeleteTimeEntryResponse != nil {
        // handle response
    }
}
```

### Parameters

| Parameter                                                                                                      | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `ctx`                                                                                                          | [context.Context](https://pkg.go.dev/context#Context)                                                          | :heavy_check_mark:                                                                                             | The context to use for the request.                                                                            |
| `request`                                                                                                      | [operations.AccountingTimeEntriesDeleteRequest](../../models/operations/accountingtimeentriesdeleterequest.md) | :heavy_check_mark:                                                                                             | The request object to use for the request.                                                                     |
| `opts`                                                                                                         | [][operations.Option](../../models/operations/option.md)                                                       | :heavy_minus_sign:                                                                                             | The options for this request.                                                                                  |

### Response

**[*operations.AccountingTimeEntriesDeleteResponse](../../models/operations/accountingtimeentriesdeleteresponse.md), error**

### Errors

| Error Type                         | Status Code                        | Content Type                       |
| ---------------------------------- | ---------------------------------- | ---------------------------------- |
| apierrors.BadRequestResponse       | 400                                | application/json                   |
| apierrors.UnauthorizedResponse     | 401                                | application/json                   |
| apierrors.PaymentRequiredResponse  | 402                                | application/json                   |
| apierrors.NotFoundResponse         | 404                                | application/json                   |
| apierrors.MethodNotAllowedResponse | 405                                | application/json                   |
| apierrors.UnprocessableResponse    | 422                                | application/json                   |
| apierrors.APIError                 | 4XX, 5XX                           | \*/\*                              |