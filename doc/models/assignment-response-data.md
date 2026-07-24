
# Assignment Response Data

*This model accepts additional fields of type Object.*

## Structure

`AssignmentResponseData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assignment_id` | `UUID \| String` | Optional | - |
| `carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | - |
| `effective_date` | `Date` | Optional | - |
| `recorded_at` | `DateTime` | Optional | - |
| `status` | `Integer` | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example

```ruby
assignment_response_data = AssignmentResponseData.new(
  assignment_id: '000005b2-0000-0000-0000-000000000000',
  carrier: Carrier.new(
    carrier_name: 'carrierName0',
    dot_number: 'dotNumber6',
    mc_number: 'mcNumber0',
    scac: 'scac2'
  ),
  effective_date: Date.iso8601('2016-03-13'),
  recorded_at: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  status: 156,
  additional_properties: {
    'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
  }
)
```

