
# Payment

## Structure

`Payment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currency` | `String` | Optional | - |
| `due_date` | `Date` | Optional | - |
| `invoice_amount` | `Float` | Optional | - |
| `paid_amount` | `Float` | Optional | - |

## Example

```ruby
payment = Payment.new(
  currency: 'currency6',
  due_date: Date.iso8601('2016-03-13'),
  invoice_amount: 88.04,
  paid_amount: 106.6
)
```

