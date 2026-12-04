# WebhookEventType

## Example Usage

```go
import (
	"github.com/apideck-libraries/sdk-go/models/components"
)

value := components.WebhookEventTypeWildcard

// Open enum: custom values can be created with a direct type cast
custom := components.WebhookEventType("custom_value")
```


## Values

| Name                                                   | Value                                                  |
| ------------------------------------------------------ | ------------------------------------------------------ |
| `WebhookEventTypeWildcard`                             | *                                                      |
| `WebhookEventTypeCrmActivityCreated`                   | crm.activity.created                                   |
| `WebhookEventTypeCrmActivityUpdated`                   | crm.activity.updated                                   |
| `WebhookEventTypeCrmActivityDeleted`                   | crm.activity.deleted                                   |
| `WebhookEventTypeCrmCompanyCreated`                    | crm.company.created                                    |
| `WebhookEventTypeCrmCompanyUpdated`                    | crm.company.updated                                    |
| `WebhookEventTypeCrmCompanyDeleted`                    | crm.company.deleted                                    |
| `WebhookEventTypeCrmContactCreated`                    | crm.contact.created                                    |
| `WebhookEventTypeCrmContactUpdated`                    | crm.contact.updated                                    |
| `WebhookEventTypeCrmContactDeleted`                    | crm.contact.deleted                                    |
| `WebhookEventTypeCrmLeadCreated`                       | crm.lead.created                                       |
| `WebhookEventTypeCrmLeadUpdated`                       | crm.lead.updated                                       |
| `WebhookEventTypeCrmLeadDeleted`                       | crm.lead.deleted                                       |
| `WebhookEventTypeCrmNoteCreated`                       | crm.note.created                                       |
| `WebhookEventTypeCrmNoteUpdated`                       | crm.note.updated                                       |
| `WebhookEventTypeCrmNoteDeleted`                       | crm.note.deleted                                       |
| `WebhookEventTypeCrmOpportunityCreated`                | crm.opportunity.created                                |
| `WebhookEventTypeCrmOpportunityUpdated`                | crm.opportunity.updated                                |
| `WebhookEventTypeCrmOpportunityDeleted`                | crm.opportunity.deleted                                |
| `WebhookEventTypeLeadLeadCreated`                      | lead.lead.created                                      |
| `WebhookEventTypeLeadLeadUpdated`                      | lead.lead.updated                                      |
| `WebhookEventTypeLeadLeadDeleted`                      | lead.lead.deleted                                      |
| `WebhookEventTypeVaultConnectionCreated`               | vault.connection.created                               |
| `WebhookEventTypeVaultConnectionUpdated`               | vault.connection.updated                               |
| `WebhookEventTypeVaultConnectionDisabled`              | vault.connection.disabled                              |
| `WebhookEventTypeVaultConnectionDeleted`               | vault.connection.deleted                               |
| `WebhookEventTypeVaultConnectionCallable`              | vault.connection.callable                              |
| `WebhookEventTypeVaultConnectionRevoked`               | vault.connection.revoked                               |
| `WebhookEventTypeVaultConnectionMigrated`              | vault.connection.migrated                              |
| `WebhookEventTypeVaultConnectionTokenRefreshFailed`    | vault.connection.token_refresh.failed                  |
| `WebhookEventTypeVaultConnectionTokenRefreshPending`   | vault.connection.token_refresh.pending                 |
| `WebhookEventTypeVaultConnectionTokenRefreshRecovered` | vault.connection.token_refresh.recovered               |
| `WebhookEventTypeVaultConnectionDownstreamDegraded`    | vault.connection.downstream.degraded                   |
| `WebhookEventTypeVaultConnectionDownstreamRecovered`   | vault.connection.downstream.recovered                  |
| `WebhookEventTypeAtsJobCreated`                        | ats.job.created                                        |
| `WebhookEventTypeAtsJobUpdated`                        | ats.job.updated                                        |
| `WebhookEventTypeAtsJobDeleted`                        | ats.job.deleted                                        |
| `WebhookEventTypeAtsApplicantCreated`                  | ats.applicant.created                                  |
| `WebhookEventTypeAtsApplicantUpdated`                  | ats.applicant.updated                                  |
| `WebhookEventTypeAtsApplicantDeleted`                  | ats.applicant.deleted                                  |
| `WebhookEventTypeAccountingCustomerCreated`            | accounting.customer.created                            |
| `WebhookEventTypeAccountingCustomerUpdated`            | accounting.customer.updated                            |
| `WebhookEventTypeAccountingCustomerDeleted`            | accounting.customer.deleted                            |
| `WebhookEventTypeAccountingInvoiceCreated`             | accounting.invoice.created                             |
| `WebhookEventTypeAccountingInvoiceUpdated`             | accounting.invoice.updated                             |
| `WebhookEventTypeAccountingInvoiceDeleted`             | accounting.invoice.deleted                             |
| `WebhookEventTypeAccountingInvoiceItemCreated`         | accounting.invoice_item.created                        |
| `WebhookEventTypeAccountingInvoiceItemUpdated`         | accounting.invoice_item.updated                        |
| `WebhookEventTypeAccountingInvoiceItemDeleted`         | accounting.invoice_item.deleted                        |
| `WebhookEventTypeAccountingLedgerAccountCreated`       | accounting.ledger_account.created                      |
| `WebhookEventTypeAccountingLedgerAccountUpdated`       | accounting.ledger_account.updated                      |
| `WebhookEventTypeAccountingLedgerAccountDeleted`       | accounting.ledger_account.deleted                      |
| `WebhookEventTypeAccountingTaxRateCreated`             | accounting.tax_rate.created                            |
| `WebhookEventTypeAccountingTaxRateUpdated`             | accounting.tax_rate.updated                            |
| `WebhookEventTypeAccountingTaxRateDeleted`             | accounting.tax_rate.deleted                            |
| `WebhookEventTypeAccountingBillCreated`                | accounting.bill.created                                |
| `WebhookEventTypeAccountingBillUpdated`                | accounting.bill.updated                                |
| `WebhookEventTypeAccountingBillDeleted`                | accounting.bill.deleted                                |
| `WebhookEventTypeAccountingBillPaymentCreated`         | accounting.bill_payment.created                        |
| `WebhookEventTypeAccountingBillPaymentUpdated`         | accounting.bill_payment.updated                        |
| `WebhookEventTypeAccountingBillPaymentDeleted`         | accounting.bill_payment.deleted                        |
| `WebhookEventTypeAccountingPaymentCreated`             | accounting.payment.created                             |
| `WebhookEventTypeAccountingPaymentUpdated`             | accounting.payment.updated                             |
| `WebhookEventTypeAccountingPaymentDeleted`             | accounting.payment.deleted                             |
| `WebhookEventTypeAccountingSupplierCreated`            | accounting.supplier.created                            |
| `WebhookEventTypeAccountingSupplierUpdated`            | accounting.supplier.updated                            |
| `WebhookEventTypeAccountingSupplierDeleted`            | accounting.supplier.deleted                            |
| `WebhookEventTypeAccountingPurchaseOrderCreated`       | accounting.purchase_order.created                      |
| `WebhookEventTypeAccountingPurchaseOrderUpdated`       | accounting.purchase_order.updated                      |
| `WebhookEventTypeAccountingPurchaseOrderDeleted`       | accounting.purchase_order.deleted                      |
| `WebhookEventTypeAccountingCreditNoteCreated`          | accounting.credit_note.created                         |
| `WebhookEventTypeAccountingCreditNoteUpdated`          | accounting.credit_note.updated                         |
| `WebhookEventTypeAccountingCreditNoteDeleted`          | accounting.credit_note.deleted                         |
| `WebhookEventTypePosOrderCreated`                      | pos.order.created                                      |
| `WebhookEventTypePosOrderUpdated`                      | pos.order.updated                                      |
| `WebhookEventTypePosOrderDeleted`                      | pos.order.deleted                                      |
| `WebhookEventTypePosProductCreated`                    | pos.product.created                                    |
| `WebhookEventTypePosProductUpdated`                    | pos.product.updated                                    |
| `WebhookEventTypePosProductDeleted`                    | pos.product.deleted                                    |
| `WebhookEventTypePosPaymentCreated`                    | pos.payment.created                                    |
| `WebhookEventTypePosPaymentUpdated`                    | pos.payment.updated                                    |
| `WebhookEventTypePosPaymentDeleted`                    | pos.payment.deleted                                    |
| `WebhookEventTypePosMerchantCreated`                   | pos.merchant.created                                   |
| `WebhookEventTypePosMerchantUpdated`                   | pos.merchant.updated                                   |
| `WebhookEventTypePosMerchantDeleted`                   | pos.merchant.deleted                                   |
| `WebhookEventTypePosLocationCreated`                   | pos.location.created                                   |
| `WebhookEventTypePosLocationUpdated`                   | pos.location.updated                                   |
| `WebhookEventTypePosLocationDeleted`                   | pos.location.deleted                                   |
| `WebhookEventTypePosItemCreated`                       | pos.item.created                                       |
| `WebhookEventTypePosItemUpdated`                       | pos.item.updated                                       |
| `WebhookEventTypePosItemDeleted`                       | pos.item.deleted                                       |
| `WebhookEventTypePosModifierCreated`                   | pos.modifier.created                                   |
| `WebhookEventTypePosModifierUpdated`                   | pos.modifier.updated                                   |
| `WebhookEventTypePosModifierDeleted`                   | pos.modifier.deleted                                   |
| `WebhookEventTypePosModifierGroupCreated`              | pos.modifier-group.created                             |
| `WebhookEventTypePosModifierGroupUpdated`              | pos.modifier-group.updated                             |
| `WebhookEventTypePosModifierGroupDeleted`              | pos.modifier-group.deleted                             |
| `WebhookEventTypeHrisEmployeeCreated`                  | hris.employee.created                                  |
| `WebhookEventTypeHrisEmployeeUpdated`                  | hris.employee.updated                                  |
| `WebhookEventTypeHrisEmployeeDeleted`                  | hris.employee.deleted                                  |
| `WebhookEventTypeHrisEmployeeTerminated`               | hris.employee.terminated                               |
| `WebhookEventTypeHrisCompanyCreated`                   | hris.company.created                                   |
| `WebhookEventTypeHrisCompanyUpdated`                   | hris.company.updated                                   |
| `WebhookEventTypeHrisCompanyDeleted`                   | hris.company.deleted                                   |
| `WebhookEventTypeHrisTimeOffRequestCreated`            | hris.time-off-request.created                          |
| `WebhookEventTypeHrisTimeOffRequestUpdated`            | hris.time-off-request.updated                          |
| `WebhookEventTypeHrisTimeOffRequestDeleted`            | hris.time-off-request.deleted                          |
| `WebhookEventTypeFileStorageFileCreated`               | file-storage.file.created                              |
| `WebhookEventTypeFileStorageFileUpdated`               | file-storage.file.updated                              |
| `WebhookEventTypeFileStorageFileDeleted`               | file-storage.file.deleted                              |
| `WebhookEventTypeFileStorageDriveUpdated`              | file-storage.drive.updated                             |
| `WebhookEventTypeIssueTrackingTicketCreated`           | issue-tracking.ticket.created                          |
| `WebhookEventTypeIssueTrackingTicketUpdated`           | issue-tracking.ticket.updated                          |
| `WebhookEventTypeIssueTrackingTicketDeleted`           | issue-tracking.ticket.deleted                          |
| `WebhookEventTypeAtsApplicationCreated`                | ats.application.created                                |
| `WebhookEventTypeAtsApplicationUpdated`                | ats.application.updated                                |
| `WebhookEventTypeAtsApplicationDeleted`                | ats.application.deleted                                |
| `WebhookEventTypeAccountingExpenseCreated`             | accounting.expense.created                             |
| `WebhookEventTypeAccountingExpenseUpdated`             | accounting.expense.updated                             |
| `WebhookEventTypeAccountingExpenseDeleted`             | accounting.expense.deleted                             |
| `WebhookEventTypeEcommerceOrderCreated`                | ecommerce.order.created                                |
| `WebhookEventTypeEcommerceOrderUpdated`                | ecommerce.order.updated                                |
| `WebhookEventTypeEcommerceOrderDeleted`                | ecommerce.order.deleted                                |
| `WebhookEventTypeEcommerceOrderPaid`                   | ecommerce.order.paid                                   |
| `WebhookEventTypeEcommerceOrderShipped`                | ecommerce.order.shipped                                |
| `WebhookEventTypeEcommerceOrderRefunded`               | ecommerce.order.refunded                               |
| `WebhookEventTypeEcommerceOrderDelivered`              | ecommerce.order.delivered                              |
| `WebhookEventTypeEcommerceProductCreated`              | ecommerce.product.created                              |
| `WebhookEventTypeEcommerceProductUpdated`              | ecommerce.product.updated                              |
| `WebhookEventTypeEcommerceProductDeleted`              | ecommerce.product.deleted                              |
| `WebhookEventTypeEcommerceCustomerCreated`             | ecommerce.customer.created                             |
| `WebhookEventTypeEcommerceCustomerUpdated`             | ecommerce.customer.updated                             |
| `WebhookEventTypeEcommerceCustomerDeleted`             | ecommerce.customer.deleted                             |
| `WebhookEventTypeAccountingQuoteCreated`               | accounting.quote.created                               |
| `WebhookEventTypeAccountingQuoteUpdated`               | accounting.quote.updated                               |
| `WebhookEventTypeAccountingQuoteDeleted`               | accounting.quote.deleted                               |
| `WebhookEventTypeAccountingProjectCreated`             | accounting.project.created                             |
| `WebhookEventTypeAccountingProjectUpdated`             | accounting.project.updated                             |
| `WebhookEventTypeAccountingProjectDeleted`             | accounting.project.deleted                             |
| `WebhookEventTypeAccountingTrackingCategoryCreated`    | accounting.tracking_category.created                   |
| `WebhookEventTypeAccountingTrackingCategoryUpdated`    | accounting.tracking_category.updated                   |
| `WebhookEventTypeAccountingTrackingCategoryDeleted`    | accounting.tracking_category.deleted                   |
| `WebhookEventTypeAccountingSalesReceiptCreated`        | accounting.sales_receipt.created                       |
| `WebhookEventTypeAccountingSalesReceiptUpdated`        | accounting.sales_receipt.updated                       |
| `WebhookEventTypeAccountingSalesReceiptDeleted`        | accounting.sales_receipt.deleted                       |
| `WebhookEventTypeAccountingRefundCreated`              | accounting.refund.created                              |
| `WebhookEventTypeAccountingRefundUpdated`              | accounting.refund.updated                              |
| `WebhookEventTypeAccountingRefundDeleted`              | accounting.refund.deleted                              |
| `WebhookEventTypeAccountingJournalEntryCreated`        | accounting.journal_entry.created                       |
| `WebhookEventTypeAccountingJournalEntryUpdated`        | accounting.journal_entry.updated                       |
| `WebhookEventTypeAccountingJournalEntryDeleted`        | accounting.journal_entry.deleted                       |
| `WebhookEventTypeAccountingEmployeeCreated`            | accounting.employee.created                            |
| `WebhookEventTypeAccountingEmployeeUpdated`            | accounting.employee.updated                            |
| `WebhookEventTypeAccountingEmployeeDeleted`            | accounting.employee.deleted                            |
| `WebhookEventTypeAccountingSalesOrderCreated`          | accounting.sales_order.created                         |
| `WebhookEventTypeAccountingSalesOrderUpdated`          | accounting.sales_order.updated                         |
| `WebhookEventTypeAccountingSalesOrderDeleted`          | accounting.sales_order.deleted                         |