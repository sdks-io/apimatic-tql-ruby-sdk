
# Payment

Payment and billing details for this invoice.

*This model accepts additional fields of type Object.*

## Structure

`Payment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoice_amount` | `Float` | Optional | Total invoiced amount. |
| `paid_amount` | `Float` | Optional | Amount paid against this invoice so far. |
| `currency` | `String` | Optional | [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) currency code. |
| `due_date` | `Date` | Optional | Payment due date. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "invoiceAmount": 225.0,
  "paidAmount": 0.0,
  "currency": "USD",
  "dueDate": "2026-02-16",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

