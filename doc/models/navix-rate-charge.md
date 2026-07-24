
# Navix Rate Charge

## Structure

`NavixRateCharge`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | - |
| `description` | `String` | Optional | - |
| `amount` | `Float` | Optional | - |
| `rate` | `Float` | Optional | - |
| `quantity` | `Float` | Optional | - |
| `qualifier` | [`RatingChargeQualifier`](../../doc/models/rating-charge-qualifier.md) | Optional | - |

## Example

```ruby
navix_rate_charge = NavixRateCharge.new(
  code: 'Code0',
  description: 'Description6',
  amount: 189.12,
  rate: 127.48,
  quantity: 136.46
)
```

