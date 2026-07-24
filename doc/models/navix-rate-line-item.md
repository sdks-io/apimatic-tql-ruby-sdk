
# Navix Rate Line Item

## Structure

`NavixRateLineItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `String` | Optional | - |
| `handling_unit` | `String` | Optional | - |
| `handling_unit_code` | `String` | Optional | - |
| `handling_unit_count` | `Float` | Optional | - |
| `weight_unit` | `String` | Optional | - |
| `mclass` | `Float` | Optional | - |
| `height` | `Float` | Optional | - |
| `width` | `Float` | Optional | - |
| `length` | `Float` | Optional | - |
| `weight` | `Float` | Optional | - |
| `stackable` | `TrueClass \| FalseClass` | Optional | - |

## Example

```ruby
navix_rate_line_item = NavixRateLineItem.new(
  description: 'description0',
  handling_unit: 'handlingUnit2',
  handling_unit_code: 'handlingUnitCode4',
  handling_unit_count: 63.06,
  weight_unit: 'weightUnit4'
)
```

