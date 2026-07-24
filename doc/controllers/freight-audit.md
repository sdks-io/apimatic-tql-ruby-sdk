# Freight Audit

```ruby
freight_audit_api = client.freight_audit
```

## Class Name

`FreightAuditApi`


# Receive Navix Webhook

The catch-all {*path} route parameter allows Navix to target any sub-path
(e.g., /api/v1/FreightAudit/navix, /api/v1/FreightAudit/navix/invoices).
The path value is captured for logging but does not affect processing.

```ruby
def receive_navix_webhook(path,
                          x_tenant_id,
                          body,
                          api_version: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `path` | `String` | Template, Required | Optional sub-path captured from the URL (for logging only). |
| `x_tenant_id` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`NavixWebhookRequest`](../../doc/models/navix-webhook-request.md) | Body, Required | Token to cancel the operation. |
| `api_version` | `String` | Query, Optional | - |

## Response Type

**202**: The event was accepted and published for asynchronous processing.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type `Mixed`.

## Example Usage

```ruby
path = 'path6'

x_tenant_id = 'X-Tenant-Id8'

body = NavixWebhookRequest.new

result = freight_audit_api.receive_navix_webhook(
  path,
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
| 400 | The request body could not be deserialized into a valid Navix webhook payload. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |
| 401 | The `X-Tenant-Id` header is missing or empty. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |

