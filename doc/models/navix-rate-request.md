
# Navix Rate Request

## Structure

`NavixRateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uuid` | `String` | Optional | - |
| `freight_charge_terms` | `String` | Optional | - |
| `external_order_id` | `String` | Optional | - |
| `ship_date` | `DateTime` | Optional | - |
| `delivery_date` | `DateTime` | Optional | - |
| `customer` | [`NavixRateCustomer`](../../doc/models/navix-rate-customer.md) | Optional | - |
| `vendor` | [`NavixRateVendor`](../../doc/models/navix-rate-vendor.md) | Optional | - |
| `vendor_charges` | [`Array[NavixRateRequestedCharge]`](../../doc/models/navix-rate-requested-charge.md) | Optional | - |
| `stops` | [`Array[NavixRateStop]`](../../doc/models/navix-rate-stop.md) | Optional | - |
| `line_items` | [`Array[NavixRateLineItem]`](../../doc/models/navix-rate-line-item.md) | Optional | - |

## Example

```ruby
navix_rate_request = NavixRateRequest.new(
  uuid: 'uuid6',
  freight_charge_terms: 'freightChargeTerms0',
  external_order_id: 'externalOrderId0',
  ship_date: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  delivery_date: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z')
)
```

