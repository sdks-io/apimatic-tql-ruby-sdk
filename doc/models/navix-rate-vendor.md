
# Navix Rate Vendor

*This model accepts additional fields of type Object.*

## Structure

`NavixRateVendor`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `external_id` | `String` | Optional | - |
| `scac` | `String` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
navix_rate_vendor = NavixRateVendor.new(
  external_id: 'externalId6',
  scac: 'SCAC4',
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

