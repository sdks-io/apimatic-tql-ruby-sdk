
# Invoice Document

## Structure

`InvoiceDocument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `document_id` | `UUID \| String` | Optional | - |
| `document_type` | `Integer` | Optional | - |

## Example

```ruby
invoice_document = InvoiceDocument.new(
  document_id: '00001e6a-0000-0000-0000-000000000000',
  document_type: 138
)
```

