
# Document

*This model accepts additional fields of type Object.*

## Structure

`Document`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `document_id` | `UUID \| String` | Optional | System-generated document identifier. |
| `document_type` | [`DocumentType`](../../doc/models/document-type.md) | Optional | Document type classification used for categorizing uploaded documents. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "documentType": "BillOfLading",
  "documentId": "00000d2e-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

