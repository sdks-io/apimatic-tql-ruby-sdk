# Loads

```ruby
loads_api = client.loads
```

## Class Name

`LoadsApi`

## Methods

* [Search Loads](../../doc/controllers/loads.md#search-loads)
* [Get Load](../../doc/controllers/loads.md#get-load)


# Search Loads

```ruby
def search_loads(x_tenant_id,
                 body,
                 api_version: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `x_tenant_id` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `body` | [`SearchRequest`](../../doc/models/search-request.md) | Body, Required | Cancellation token. |
| `api_version` | `String` | Query, Optional | - |

## Response Type

**200**: Paginated list of matching loads.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`SearchResponse`](../../doc/models/search-response.md).

## Example Usage

```ruby
x_tenant_id = 'X-Tenant-Id8'

body = SearchRequest.new

result = loads_api.search_loads(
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
| 400 | Invalid filter criteria or pagination parameters. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |


# Get Load

```ruby
def get_load(load_number,
             x_tenant_id,
             api_version: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `load_number` | `String` | Template, Required | The TQL load number. |
| `x_tenant_id` | `String` | Header, Required | Tenant identifier stamped by APIM. Required on all requests. |
| `api_version` | `String` | Query, Optional | - |

## Response Type

**200**: Load found.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`LoadResponse`](../../doc/models/load-response.md).

## Example Usage

```ruby
load_number = 'loadNumber4'

x_tenant_id = 'X-Tenant-Id8'

result = loads_api.get_load(
  load_number,
  x_tenant_id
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
| 404 | No load exists with the specified load number. | [`ProblemDetailsException`](../../doc/models/problem-details-exception.md) |

