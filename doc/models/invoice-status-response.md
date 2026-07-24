
# Invoice Status Response

## Structure

`InvoiceStatusResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`InvoiceStatusResponseData`](../../doc/models/invoice-status-response-data.md) | Optional | - |
| `errors` | `Array[String]` | Optional | - |
| `is_success` | `TrueClass \| FalseClass` | Optional | - |

## Example

```ruby
invoice_status_response = InvoiceStatusResponse.new(
  data: InvoiceStatusResponseData.new(
    completed_at: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
    currency: 'currency0',
    documents: [
      125,
      126,
      127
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
    invoice_number: 'invoiceNumber0',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  errors: [
    'errors7'
  ],
  is_success: false
)
```

