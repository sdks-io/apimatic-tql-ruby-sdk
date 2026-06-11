
# Load Detail

Basic details of a TQL load.

*This model accepts additional fields of type Object.*

## Structure

`LoadDetail`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `load_number` | `String` | Optional | The TQL load number. |
| `pro_number` | `String` | Optional | Carrier's PRO (progressive) number, if available. |
| `bol_number` | `String` | Optional | Bill of Lading number, if available. |
| `status` | [`LoadStatus`](../../doc/models/load-status.md) | Optional | Current status of a TQL load. |
| `carrier` | [`Carrier2`](../../doc/models/carrier-2.md) | Optional | Carrier assigned to this load. |
| `ship_date` | `Date` | Optional | Date the load was (or is scheduled to be) picked up. |
| `delivery_date` | `Date` | Optional | Date the load was (or is scheduled to be) delivered. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "loadNumber": "LD-2026-00142",
  "proNumber": "PRO-20260401-001",
  "bolNumber": "BOL-88421",
  "status": "Delivered",
  "shipDate": "2026-04-10",
  "deliveryDate": "2026-04-12",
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
```

