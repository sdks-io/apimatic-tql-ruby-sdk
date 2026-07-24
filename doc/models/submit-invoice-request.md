
# Submit Invoice Request

## Structure

`SubmitInvoiceRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - |
| `carrier_invoice_number` | `String` | Optional | - |
| `charges` | [`Array[Charge]`](../../doc/models/charge.md) | Optional | - |
| `factoring_company` | [`FactoringCompany`](../../doc/models/factoring-company.md) | Optional | - |
| `invoice_date` | `Date` | Optional | - |
| `invoice_due_date` | `Date` | Optional | - |
| `invoice_number` | `String` | Optional | - |
| `items` | [`Array[LineItem]`](../../doc/models/line-item.md) | Optional | - |
| `load_number` | `String` | Optional | - |
| `payment_terms` | `String` | Optional | - |
| `reference_numbers` | [`Array[ReferenceNumber]`](../../doc/models/reference-number.md) | Optional | - |
| `stops` | [`Array[Stop]`](../../doc/models/stop.md) | Optional | - |
| `type` | `Integer` | Optional | - |

## Example

```ruby
submit_invoice_request = SubmitInvoiceRequest.new(
  carrier: Carrier.new(
    carrier_name: 'carrierName0',
    dot_number: 'dotNumber6',
    mc_number: 'mcNumber0',
    scac: 'scac2'
  ),
  carrier_invoice_number: 'carrierInvoiceNumber6',
  charges: [
    Charge.new(
      amount: 72.98,
      charge_code: ChargeCode.new(
        description: 'description6',
        origin: 182,
        value: 'value8'
      ),
      currency: 'currency6',
      external_id: 'externalId8',
      item_id: 'itemId2'
    ),
    Charge.new(
      amount: 72.98,
      charge_code: ChargeCode.new(
        description: 'description6',
        origin: 182,
        value: 'value8'
      ),
      currency: 'currency6',
      external_id: 'externalId8',
      item_id: 'itemId2'
    ),
    Charge.new(
      amount: 72.98,
      charge_code: ChargeCode.new(
        description: 'description6',
        origin: 182,
        value: 'value8'
      ),
      currency: 'currency6',
      external_id: 'externalId8',
      item_id: 'itemId2'
    )
  ],
  factoring_company: FactoringCompany.new(
    company_name: 'companyName2',
    email: 'email6',
    phone: 'phone0'
  ),
  invoice_date: Date.iso8601('2016-03-13')
)
```

