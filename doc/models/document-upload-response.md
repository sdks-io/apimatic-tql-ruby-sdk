
# Document Upload Response

Acknowledgement that the document was accepted for processing.

*This model accepts additional fields of type Object.*

## Structure

`DocumentUploadResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `document_id` | `UUID \| String` | Optional | System-generated unique identifier for this document. |
| `invoice_number` | `String` | Optional | The invoice this document was linked to. |
| `document_type` | [`DocumentType`](../../doc/models/document-type.md) | Optional | Document type classification used for categorizing uploaded documents. |
| `status` | [`Status`](../../doc/models/status.md) | Optional | Processing status of this document. |
| `tags` | `Hash[String, String]` | Optional | The tags that were submitted with this document (echoed back). |
| `received_at` | `DateTime` | Optional | UTC timestamp when the document was received. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "documentType": "BillOfLading",
  "status": "Received",
  "documentId": "0000002a-0000-0000-0000-000000000000",
  "invoiceNumber": "invoiceNumber4",
  "tags": {
    "key0": "tags9"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

