
# Submit Invoice Response

## Structure

`SubmitInvoiceResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`SubmitInvoiceResponseData`](../../doc/models/submit-invoice-response-data.md) | Optional | - |
| `errors` | `Array[String]` | Optional | - |
| `is_success` | `TrueClass \| FalseClass` | Optional | - |

## Example

```ruby
submit_invoice_response = SubmitInvoiceResponse.new(
  data: SubmitInvoiceResponseData.new(
    invoice_number: 'invoiceNumber0',
    received_at: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
    status: 78,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  errors: [
    'errors1'
  ],
  is_success: false
)
```

