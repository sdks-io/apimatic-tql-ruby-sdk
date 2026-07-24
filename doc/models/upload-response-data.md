
# Upload Response Data

*This model accepts additional fields of type Object.*

## Structure

`UploadResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `document_id` | `UUID \| String` | Optional | - |
| `invoice_number` | `String` | Optional | - |
| `received_at` | `DateTime` | Optional | - |
| `tags` | `Hash[String, String]` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
upload_response_data = UploadResponseData.new(
  document_id: '000015e2-0000-0000-0000-000000000000',
  invoice_number: 'invoiceNumber4',
  received_at: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  tags: {
    'key0' => 'tags9',
    'key1' => 'tags0',
    'key2' => 'tags1'
  },
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

