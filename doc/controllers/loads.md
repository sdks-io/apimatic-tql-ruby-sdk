# Loads

Look up and search for TQL loads. Use these endpoints to verify that a load exists in TQL's system before submitting an invoice, or to retrieve basic load details such as carrier, status, and shipment dates.

```ruby
loads_api = client.loads
```

## Class Name

`LoadsApi`

## Methods

* [Get Load](../../doc/controllers/loads.md#get-load)
* [Search Loads](../../doc/controllers/loads.md#search-loads)


# Get Load

Retrieve basic details for a TQL load by its load number. Use this to verify a load exists in TQL's system and to confirm carrier assignment, load status, and shipment dates before submitting an invoice.

```ruby
def get_load(load_number)
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `load_number` | `String` | Template, Required | The TQL load number. |

## Requires scope

### bearerAuth

`Factoring.Read`

## Response Type

**200**: Load found.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`LoadDetail`](../../doc/models/load-detail.md).

## Example Usage

```ruby
load_number = 'LD-2026-00142'

result = loads_api.get_load(load_number)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Load not found — no load exists with the specified load number. | [`ProblemDetailsErrorException`](../../doc/models/problem-details-error-exception.md) |


# Search Loads

Search for TQL loads using optional filter criteria. Returns a paginated list of load summaries. Use this to find loads by carrier, date range, or status.

**Scoping:** Results are scoped to loads where the authenticated factoring company's assigned carriers are the carrier on the load.

**Filter logic:** Filters use **AND** across different fields and **OR** within array-valued fields.

```ruby
def search_loads(body)
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`LoadSearchRequest`](../../doc/models/load-search-request.md) | Body, Required | Search filters and pagination parameters. All filter fields are optional — omit a field to skip that filter. |

## Requires scope

### bearerAuth

`Factoring.Read`

## Response Type

**200**: Paginated list of matching loads.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`LoadSearchResponse`](../../doc/models/load-search-response.md).

## Example Usage

```ruby
body = LoadSearchRequest.new(
  page: 1,
  page_size: 25,
  load_numbers: [
    'LD-2026-00142',
    'LD-2026-00143'
  ],
  pro_numbers: [
    'PRO-20260401-001'
  ],
  bol_numbers: [
    'BOL-88421'
  ],
  statuses: [
    LoadStatus::INTRANSIT,
    LoadStatus::DELIVERED
  ],
  carrier_dot_numbers: [
    '7654321'
  ],
  carrier_mc_numbers: [
    'MC-654321'
  ],
  ship_date_after: Date.iso8601('2026-04-01'),
  ship_date_before: Date.iso8601('2026-04-30'),
  delivery_date_after: Date.iso8601('2026-04-01'),
  delivery_date_before: Date.iso8601('2026-04-30')
)

result = loads_api.search_loads(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Validation error — invalid filter criteria or pagination parameters. | [`ProblemDetailsErrorException`](../../doc/models/problem-details-error-exception.md) |

