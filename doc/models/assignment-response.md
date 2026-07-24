
# Assignment Response

## Structure

`AssignmentResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`AssignmentResponseData`](../../doc/models/assignment-response-data.md) | Optional | - |
| `errors` | `Array[String]` | Optional | - |
| `is_success` | `TrueClass \| FalseClass` | Optional | - |

## Example

```ruby
assignment_response = AssignmentResponse.new(
  data: AssignmentResponseData.new(
    assignment_id: '00000754-0000-0000-0000-000000000000',
    carrier: Carrier.new(
      carrier_name: 'carrierName0',
      dot_number: 'dotNumber6',
      mc_number: 'mcNumber0',
      scac: 'scac2'
    ),
    effective_date: Date.iso8601('2016-03-13'),
    recorded_at: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
    status: 78,
    additional_properties: {
      'exampleAdditionalProperty' => JSON.parse('{"key1":"val1","key2":"val2"}')
    }
  ),
  errors: [
    'errors9'
  ],
  is_success: false
)
```

