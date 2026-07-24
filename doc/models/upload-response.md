
# Upload Response

## Structure

`UploadResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`UploadResponseData`](../../doc/models/upload-response-data.md) | Optional | - |
| `errors` | `Array[String]` | Optional | - |
| `is_success` | `TrueClass \| FalseClass` | Optional | - |

## Example

```ruby
upload_response = UploadResponse.new(
  data: UploadResponseData.new(
    document_id: '00002416-0000-0000-0000-000000000000',
    invoice_number: 'invoiceNumber0',
    received_at: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
    tags: {
      'key0' => 'tags5',
      'key1' => 'tags6',
      'key2' => 'tags7'
    },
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

