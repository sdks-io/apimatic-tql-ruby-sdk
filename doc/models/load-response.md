
# Load Response

## Structure

`LoadResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`LoadResponseData`](../../doc/models/load-response-data.md) | Optional | - |
| `errors` | `Array[String]` | Optional | - |
| `is_success` | `TrueClass \| FalseClass` | Optional | - |

## Example

```ruby
load_response = LoadResponse.new(
  data: LoadResponseData.new(
    bol_number: 'bolNumber0',
    carrier: Carrier.new(
      carrier_name: 'carrierName0',
      dot_number: 'dotNumber6',
      mc_number: 'mcNumber0',
      scac: 'scac2'
    ),
    delivery_date: Date.iso8601('2016-03-13'),
    load_number: 'loadNumber4',
    pro_number: 'proNumber8',
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  errors: [
    'errors9',
    'errors0',
    'errors1'
  ],
  is_success: false
)
```

