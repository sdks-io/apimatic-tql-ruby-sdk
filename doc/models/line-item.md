
# Line Item

## Structure

`LineItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `String` | Optional | - |
| `freight_class` | `Float` | Optional | - |
| `handling_unit` | `String` | Optional | - |
| `handling_unit_count` | `Integer` | Optional | - |
| `item_id` | `String` | Optional | - |
| `weight` | `Float` | Optional | - |
| `weight_unit` | `String` | Optional | - |

## Example

```ruby
line_item = LineItem.new(
  description: 'description6',
  freight_class: 75.32,
  handling_unit: 'handlingUnit8',
  handling_unit_count: 84,
  item_id: 'itemId2'
)
```

