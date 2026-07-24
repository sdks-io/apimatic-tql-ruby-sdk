
# Load Slim

## Structure

`LoadSlim`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `delivery_date` | `Date` | Optional | - |
| `load_number` | `String` | Optional | - |
| `pickup_date` | `Date` | Optional | - |
| `status` | `String` | Optional | - |

## Example

```ruby
load_slim = LoadSlim.new(
  delivery_date: Date.iso8601('2016-03-13'),
  load_number: 'loadNumber4',
  pickup_date: Date.iso8601('2016-03-13'),
  status: 'status2'
)
```

