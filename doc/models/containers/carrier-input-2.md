
# Carrier Input 2

Carrier information for the invoiced shipment. At least one of `mcNumber` or `dotNumber` must be provided.

## Data Type

`CarrierInput | CarrierInput1`

## Cases

| Type |
|  --- |
| [`CarrierInput`](../../../doc/models/carrier-input.md) |
| [`CarrierInput1`](../../../doc/models/carrier-input-1.md) |

## CarrierInput

### Initialization Code

#### Example

```ruby
value = CarrierInput.new(
  mc_number: 'MC-654321',
  carrier_name: 'Swift Logistics LLC',
  dot_number: '7654321',
  scac: 'SWFT'
)
```

## CarrierInput1

### Initialization Code

#### Example

```ruby
value = CarrierInput1.new(
  dot_number: '7654321',
  carrier_name: 'Swift Logistics LLC',
  mc_number: 'MC-654321',
  scac: 'SWFT'
)
```

