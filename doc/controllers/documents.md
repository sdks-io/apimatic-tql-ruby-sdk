# Documents

```ruby
documents_api = client.documents
```

## Class Name

`DocumentsApi`

## Methods

* [Upload Document](../../doc/controllers/documents.md#upload-document)
* [Upload Document Base 64](../../doc/controllers/documents.md#upload-document-base-64)


# Upload Document

```ruby
def upload_document(x_tenant_id,
                    body,
                    api_version: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_tenant_id` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | `Object` | Body, Required | Cancellation token. |
| `api_version` | `String` | Query, Optional | - |

## Response Type

**202**: Document accepted for processing and extraction.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`UploadResponse`](../../doc/models/upload-response.md).

## Example Usage

```ruby
x_tenant_id = 'X-Tenant-Id8'

body = JSON.parse('{"key1":"val1","key2":"val2"}')

result = documents_api.upload_document(
  x_tenant_id,
  body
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
| 400 | Missing required fields or invalid document type. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |


# Upload Document Base 64

```ruby
def upload_document_base64(x_tenant_id,
                           body,
                           api_version: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_tenant_id` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`UploadRequest`](../../doc/models/upload-request.md) | Body, Required | Cancellation token. |
| `api_version` | `String` | Query, Optional | - |

## Response Type

**202**: Document accepted for processing and extraction.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`UploadResponse`](../../doc/models/upload-response.md).

## Example Usage

```ruby
x_tenant_id = 'X-Tenant-Id8'

body = UploadRequest.new

result = documents_api.upload_document_base64(
  x_tenant_id,
  body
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
| 400 | Missing required fields or invalid document type. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |

