
# Navix Rate Response

## Structure

`NavixRateResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `raw_response` | `String` | Optional | - |
| `raw_response_type` | [`RatingResponseFormat`](../../doc/models/rating-response-format.md) | Optional | - |
| `vendor_charges` | [`Array[NavixRateCharge]`](../../doc/models/navix-rate-charge.md) | Optional | - |
| `customer_charges` | [`Array[NavixRateCharge]`](../../doc/models/navix-rate-charge.md) | Optional | - |

## Example

```ruby
navix_rate_response = NavixRateResponse.new(
  raw_response: 'RawResponse6',
  raw_response_type: RatingResponseFormat::JSON,
  vendor_charges: [
    NavixRateCharge.new(
      code: 'Code4',
      description: 'Description8',
      amount: 205.66,
      rate: 145.06,
      quantity: 153
    )
  ],
  customer_charges: [
    NavixRateCharge.new(
      code: 'Code6',
      description: 'Description0',
      amount: 181.98,
      rate: 121.38,
      quantity: 129.32
    ),
    NavixRateCharge.new(
      code: 'Code6',
      description: 'Description0',
      amount: 181.98,
      rate: 121.38,
      quantity: 129.32
    ),
    NavixRateCharge.new(
      code: 'Code6',
      description: 'Description0',
      amount: 181.98,
      rate: 121.38,
      quantity: 129.32
    )
  ]
)
```

