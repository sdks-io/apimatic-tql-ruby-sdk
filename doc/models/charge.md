
# Charge

## Structure

`Charge`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `Float` | Optional | - |
| `charge_code` | [`ChargeCode`](../../doc/models/charge-code.md) | Optional | - |
| `currency` | `String` | Optional | - |
| `external_id` | `String` | Optional | - |
| `item_id` | `String` | Optional | - |

## Example

```ruby
charge = Charge.new(
  amount: 167.2,
  charge_code: ChargeCode.new(
    description: 'description6',
    origin: 182,
    value: 'value8'
  ),
  currency: 'currency8',
  external_id: 'externalId4',
  item_id: 'itemId0'
)
```

