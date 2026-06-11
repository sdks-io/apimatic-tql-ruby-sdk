
# Base 64 Document

An optional document to include with the request, encoded as a base64 string.

*This model accepts additional fields of type Object.*

## Structure

`Base64Document`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `content` | `String` | Required | Base64-encoded document content. |
| `file_name` | `String` | Required | Original file name including extension. |
| `content_type` | `String` | Required | MIME type of the document. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "content": "JVBERi0xLjQKJcfs...",
  "fileName": "NOA-SwiftLogistics.pdf",
  "contentType": "application/pdf",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

