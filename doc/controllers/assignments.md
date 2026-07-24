# Assignments

```ruby
assignments_api = client.assignments
```

## Class Name

`AssignmentsApi`


# Assign or Unassign Factoring Company

```ruby
def assign_or_unassign_factoring_company(x_tenant_id,
                                         body,
                                         api_version: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_tenant_id` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`AssignmentRequest`](../../doc/models/assignment-request.md) | Body, Required | Cancellation token. |
| `api_version` | `String` | Query, Optional | - |

## Response Type

**202**: Assignment accepted for processing.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`AssignmentResponse`](../../doc/models/assignment-response.md).

## Example Usage

```ruby
x_tenant_id = 'X-Tenant-Id8'

body = AssignmentRequest.new

result = assignments_api.assign_or_unassign_factoring_company(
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
| 400 | Missing required fields or invalid data. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |

