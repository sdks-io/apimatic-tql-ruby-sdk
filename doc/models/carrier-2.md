
# Carrier 2

Carrier assigned to this load.

*This model accepts additional fields of type Object.*

## Structure

`Carrier2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier_name` | `String` | Optional | Legal or DBA name of the carrier. |
| `mc_number` | `String` | Optional | Motor Carrier (MC) number. |
| `dot_number` | `String` | Optional | USDOT number. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "carrierName": "Swift Logistics LLC",
  "mcNumber": "MC-654321",
  "dotNumber": "7654321",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

