
# Upload Request

*This model accepts additional fields of type Object.*

## Structure

`UploadRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `content` | `String` | Optional | - |
| `content_type` | `String` | Optional | - |
| `document_type` | `Integer` | Optional | - |
| `file_name` | `String` | Optional | - |
| `invoice_number` | `String` | Optional | - |
| `tags` | `Hash[String, String]` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
upload_request = UploadRequest.new(
  content: 'content4',
  content_type: 'contentType6',
  document_type: 0,
  file_name: 'fileName4',
  invoice_number: 'invoiceNumber0',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

