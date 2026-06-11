
# Load Search Request

Search filters and pagination for querying TQL loads. All filter fields are optional.

*This model accepts additional fields of type Object.*

## Structure

`LoadSearchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `Integer` | Required | 1-based page number.<br><br>**Constraints**: `>= 1` |
| `page_size` | `Integer` | Required | Number of results per page (max 100).<br><br>**Constraints**: `>= 1`, `<= 100` |
| `load_numbers` | `Array[String]` | Optional | Filter by one or more TQL load numbers (exact match). |
| `pro_numbers` | `Array[String]` | Optional | Filter by one or more carrier PRO numbers (exact match). |
| `bol_numbers` | `Array[String]` | Optional | Filter by one or more Bill of Lading numbers (exact match). |
| `statuses` | [`Array[LoadStatus]`](../../doc/models/load-status.md) | Optional | Filter by one or more load statuses (OR within the array). |
| `carrier_dot_numbers` | `Array[String]` | Optional | Filter by one or more USDOT numbers (exact match). |
| `carrier_mc_numbers` | `Array[String]` | Optional | Filter by one or more MC numbers (exact match). |
| `ship_date_after` | `Date` | Optional | Only return loads with a ship date on or after this date. |
| `ship_date_before` | `Date` | Optional | Only return loads with a ship date before this date. |
| `delivery_date_after` | `Date` | Optional | Only return loads with a delivery date on or after this date. |
| `delivery_date_before` | `Date` | Optional | Only return loads with a delivery date before this date. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "page": 1,
  "pageSize": 25,
  "loadNumbers": [
    "LD-2026-00142",
    "LD-2026-00143"
  ],
  "proNumbers": [
    "PRO-20260401-001"
  ],
  "bolNumbers": [
    "BOL-88421"
  ],
  "statuses": [
    "InTransit",
    "Delivered"
  ],
  "carrierDotNumbers": [
    "7654321"
  ],
  "carrierMcNumbers": [
    "MC-654321"
  ],
  "shipDateAfter": "2026-04-01",
  "shipDateBefore": "2026-04-30",
  "deliveryDateAfter": "2026-04-01",
  "deliveryDateBefore": "2026-04-30",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

