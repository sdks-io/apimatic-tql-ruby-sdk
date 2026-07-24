
# Assignment Request

## Structure

`AssignmentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - |
| `document` | [`UploadRequest`](../../doc/models/upload-request.md) | Optional | - |
| `effective_date` | `Date` | Optional | - |
| `status` | `Integer` | Optional | - |

## Example

```ruby
assignment_request = AssignmentRequest.new(
  carrier: Carrier.new(
    carrier_name: 'carrierName0',
    dot_number: 'dotNumber6',
    mc_number: 'mcNumber0',
    scac: 'scac2'
  ),
  document: UploadRequest.new(
    content: 'content0',
    content_type: 'contentType2',
    document_type: 98,
    file_name: 'fileName0',
    invoice_number: 'invoiceNumber6',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  effective_date: Date.iso8601('2016-03-13'),
  status: 236
)
```

