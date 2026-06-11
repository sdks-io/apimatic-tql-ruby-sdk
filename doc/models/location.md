
# Location

Physical address of the stop.

*This model accepts additional fields of type Object.*

## Structure

`Location`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Optional | Facility or company name at this stop. |
| `address` | `String` | Optional | Street address line 1. |
| `address_2` | `String` | Optional | Street address line 2 (suite, unit, dock, etc.). |
| `city` | `String` | Optional | City name. |
| `state` | `String` | Optional | Two-letter state/province code. |
| `postal_code` | `String` | Optional | ZIP or postal code. |
| `country` | `String` | Optional | [ISO 3166-1](https://www.iso.org/iso-3166-country-codes.html) alpha-2 country code.<br><br>**Default**: `'US'` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "Acme Distribution Center",
  "address": "4289 Ivy Lane",
  "address2": "Suite 200",
  "city": "Cincinnati",
  "state": "OH",
  "postalCode": "45202",
  "country": "US",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

