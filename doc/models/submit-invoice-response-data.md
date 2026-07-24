
# Submit Invoice Response Data

*This model accepts additional fields of type Object.*

## Structure

`SubmitInvoiceResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoice_number` | `String` | Optional | - |
| `received_at` | `DateTime` | Optional | - |
| `status` | `Integer` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
submit_invoice_response_data = SubmitInvoiceResponseData.new(
  invoice_number: 'invoiceNumber8',
  received_at: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  status: 80,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

