
# Stop

## Structure

`Stop`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `location` | [`Address`](../../doc/models/address.md) | Optional | - |
| `sequence` | `Integer` | Optional | - |
| `stop_type` | `Integer` | Optional | - |

## Example

```ruby
stop = Stop.new(
  location: Address.new(
    city: 'city6',
    country: 'country8',
    line1: 'line16',
    line2: 'line28',
    name: 'name4'
  ),
  sequence: 210,
  stop_type: 82
)
```

