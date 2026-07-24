# Rating

```ruby
rating_api = client.rating
```

## Class Name

`RatingApi`


# Rate Invoice

```ruby
def rate_invoice(x_tenant_id,
                 body,
                 api_version: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_tenant_id` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`NavixRateRequest`](../../doc/models/navix-rate-request.md) | Body, Required | Cancellation token. |
| `api_version` | `String` | Query, Optional | - |

## Response Type

**200**: The invoice was rated; the body contains the rated charges.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`NavixRateResponse`](../../doc/models/navix-rate-response.md).

## Example Usage

```ruby
x_tenant_id = 'X-Tenant-Id8'

body = NavixRateRequest.new

result = rating_api.rate_invoice(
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
| 400 | The request body was missing, unparseable, or lacked the invoice/order identifiers. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |
| 401 | The `X-Tenant-Id` header is missing or empty. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |

