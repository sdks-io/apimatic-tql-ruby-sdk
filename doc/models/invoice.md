
# Invoice

## Structure

`Invoice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - |
| `documents` | [`Array[InvoiceDocument]`](../../doc/models/invoice-document.md) | Optional | - |
| `factoring_company_id` | `String` | Optional | - |
| `factoring_company_name` | `String` | Optional | - |
| `has_claim` | `TrueClass \| FalseClass` | Optional | - |
| `invoice_number` | `String` | Optional | - |
| `last_updated_at` | `DateTime` | Optional | - |
| `load` | [`LoadSlim`](../../doc/models/load-slim.md) | Optional | - |
| `payment` | [`Payment`](../../doc/models/payment.md) | Optional | - |
| `status` | `Integer` | Optional | - |
| `submitted_at` | `DateTime` | Optional | - |
| `uri` | `String` | Optional | - |

## Example

```ruby
invoice = Invoice.new(
  carrier: Carrier.new(
    carrier_name: 'carrierName0',
    dot_number: 'dotNumber6',
    mc_number: 'mcNumber0',
    scac: 'scac2'
  ),
  documents: [
    InvoiceDocument.new(
      document_id: '00000c0a-0000-0000-0000-000000000000',
      document_type: 26
    ),
    InvoiceDocument.new(
      document_id: '00000c0a-0000-0000-0000-000000000000',
      document_type: 26
    ),
    InvoiceDocument.new(
      document_id: '00000c0a-0000-0000-0000-000000000000',
      document_type: 26
    )
  ],
  factoring_company_id: 'factoringCompanyId2',
  factoring_company_name: 'factoringCompanyName8',
  has_claim: false
)
```

