
# Load Search Response

Paginated list of load search results.

*This model accepts additional fields of type Object.*

## Structure

`LoadSearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `Integer` | Optional | Current page number. |
| `page_size` | `Integer` | Optional | Number of results per page. |
| `total_count` | `Integer` | Optional | Total number of loads matching the search criteria. |
| `total_pages` | `Integer` | Optional | Total number of pages. |
| `results` | [`Array[LoadDetail]`](../../doc/models/load-detail.md) | Optional | Loads matching the search criteria for this page. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "page": 1,
  "pageSize": 25,
  "totalCount": 48,
  "totalPages": 2,
  "results": [
    {
      "loadNumber": "loadNumber0",
      "proNumber": "proNumber4",
      "bolNumber": "bolNumber6",
      "status": "Delivered",
      "carrier": {
        "carrierName": "carrierName0",
        "mcNumber": "mcNumber0",
        "dotNumber": "dotNumber6",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "loadNumber": "loadNumber0",
      "proNumber": "proNumber4",
      "bolNumber": "bolNumber6",
      "status": "Delivered",
      "carrier": {
        "carrierName": "carrierName0",
        "mcNumber": "mcNumber0",
        "dotNumber": "dotNumber6",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

