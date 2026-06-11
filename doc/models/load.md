
# Load

TQL load details associated with this invoice.

*This model accepts additional fields of type Object.*

## Structure

`Load`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `load_number` | `String` | Optional | The TQL load number. |
| `status` | `String` | Optional | Current status of the underlying TQL load. |
| `pickup_date` | `Date` | Optional | Date the load was picked up. |
| `delivery_date` | `Date` | Optional | Date the load was delivered. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "loadNumber": "35248158",
  "status": "Delivered",
  "pickupDate": "2026-01-15",
  "deliveryDate": "2026-01-16",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

