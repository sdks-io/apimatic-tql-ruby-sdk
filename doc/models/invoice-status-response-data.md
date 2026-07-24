
# Invoice Status Response Data

*This model accepts additional fields of type Object.*

## Structure

`InvoiceStatusResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `completed_at` | `DateTime` | Optional | - |
| `currency` | `String` | Optional | - |
| `documents` | `Array[Integer]` | Optional | - |
| `issues` | [`Array[InvoiceIssue]`](../../doc/models/invoice-issue.md) | Optional | - |
| `invoice_number` | `String` | Optional | - |
| `load_number` | `String` | Optional | - |
| `received_at` | `DateTime` | Optional | - |
| `status` | `Integer` | Optional | - |
| `total_charge_amount` | `Float` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
invoice_status_response_data = InvoiceStatusResponseData.new(
  completed_at: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  currency: 'currency4',
  documents: [
    163,
    164,
    165
  ],
  issues: [
    InvoiceIssue.new(
      code: 'code6',
      created_at: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
      exception_id: '0000139c-0000-0000-0000-000000000000',
      field: 'field2',
      message: 'message8'
    )
  ],
  invoice_number: 'invoiceNumber4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

