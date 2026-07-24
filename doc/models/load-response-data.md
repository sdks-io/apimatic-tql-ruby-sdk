
# Load Response Data

*This model accepts additional fields of type Object.*

## Structure

`LoadResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bol_number` | `String` | Optional | - |
| `carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - |
| `delivery_date` | `Date` | Optional | - |
| `load_number` | `String` | Optional | - |
| `pro_number` | `String` | Optional | - |
| `ship_date` | `Date` | Optional | - |
| `status` | `Integer` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
load_response_data = LoadResponseData.new(
  bol_number: 'bolNumber6',
  carrier: Carrier.new(
    carrier_name: 'carrierName0',
    dot_number: 'dotNumber6',
    mc_number: 'mcNumber0',
    scac: 'scac2'
  ),
  delivery_date: Date.iso8601('2016-03-13'),
  load_number: 'loadNumber0',
  pro_number: 'proNumber4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

