
# Base 64 Document Upload Request

JSON request to upload a document as a base64-encoded string, linked to an invoice.

*This model accepts additional fields of type Object.*

## Structure

`Base64DocumentUploadRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoice_number` | `String` | Required | The factoring company's invoice number this document is associated with. |
| `document_type` | [`DocumentType`](../../doc/models/document-type.md) | Required | Document type classification used for categorizing uploaded documents. |
| `document` | [`Base64Document`](../../doc/models/base-64-document.md) | Required | An optional document to include with the request, encoded as a base64 string. |
| `tags` | `Hash[String, String]` | Optional | Arbitrary key-value metadata tags for this document. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "invoiceNumber": "invoiceNumber2",
  "documentType": "BillOfLading",
  "document": {
    "content": "JVBERi0xLjQKJcfs...",
    "fileName": "NOA-SwiftLogistics.pdf",
    "contentType": "application/pdf",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "tags": {
    "shortage": "2",
    "palletCount": "14"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

