# Documents

Upload supporting documents such as Bills of Lading, rate confirmations, proof of delivery, and carrier invoices. Documents are automatically parsed and linked to the appropriate invoice.

```ruby
documents_api = client.documents
```

## Class Name

`DocumentsApi`

## Methods

* [Upload Document](../../doc/controllers/documents.md#upload-document)
* [Upload Document Base 64](../../doc/controllers/documents.md#upload-document-base-64)


# Upload Document

Upload a document via `multipart/form-data` and associate it with an invoice. The request contains two parts:

- **file** — the raw binary document content
- **metadata** — a JSON string containing the invoice ID,
  document type, optional file name, and key-value tags
  (e.g., `"shortage": "2"`, `"palletCount": "14"`)

**Supported document types** are listed in the `DocumentType` enum.

Accepted asynchronously — returns `202` with a document receipt. To upload multiple documents, make one request per document.

```ruby
def upload_document(file,
                    metadata)
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file` | `File \| UploadIO` | Form, Required | The document file content. |
| `metadata` | [`DocumentUploadMetadata`](../../doc/models/document-upload-metadata.md) | Form (JSON-Encoded), Required | Metadata for the document upload, provided as the `metadata` part of the `multipart/form-data` request. Specifies the invoice linkage, document classification, and optional tags. |

## Requires scope

### bearerAuth

`Factoring.Write`

## Response Type

**202**: Document accepted for processing and extraction.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`DocumentUploadResponse`](../../doc/models/document-upload-response.md).

## Example Usage

```ruby
file = FileWrapper.new(File::open('dummy_file', 'rb'), content_type: 'optional-content-type')

metadata = DocumentUploadMetadata.new(
  invoice_number: 'invoiceNumber6',
  document_type: DocumentType::BILLOFLADING,
  file_name: 'BOL-LD-2026-00142.pdf',
  tags: {
    'shortage' => '2',
    'palletCount' => '14',
    'sealNumber' => 'SN-00482'
  }
)

result = documents_api.upload_document(
  file,
  metadata
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Validation error — missing required fields or invalid document type. | [`ProblemDetailsErrorException`](../../doc/models/problem-details-error-exception.md) |


# Upload Document Base 64

Upload a document as a base64-encoded string in a JSON request body and associate it with an invoice. Use this endpoint when `multipart/form-data` is inconvenient (e.g., from environments that prefer pure JSON payloads).

**Supported document types** are listed in the `DocumentType` enum.

Accepted asynchronously — returns `202` with a document receipt. To upload multiple documents, make one request per document.

```ruby
def upload_document_base64(body)
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`Base64DocumentUploadRequest`](../../doc/models/base-64-document-upload-request.md) | Body, Required | A JSON payload containing the base64-encoded document content along with invoice linkage, document type, and optional tags. |

## Requires scope

### bearerAuth

`Factoring.Write`

## Response Type

**202**: Document accepted for processing and extraction.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`DocumentUploadResponse`](../../doc/models/document-upload-response.md).

## Example Usage

```ruby
body = Base64DocumentUploadRequest.new(
  invoice_number: 'invoiceNumber6',
  document_type: DocumentType::BILLOFLADING,
  document: Base64Document.new(
    content: 'JVBERi0xLjQKJcfs...',
    file_name: 'NOA-SwiftLogistics.pdf',
    content_type: 'application/pdf'
  ),
  tags: {
    'shortage' => '2',
    'palletCount' => '14'
  }
)

result = documents_api.upload_document_base64(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Validation error — missing required fields or invalid document type. | [`ProblemDetailsErrorException`](../../doc/models/problem-details-error-exception.md) |

