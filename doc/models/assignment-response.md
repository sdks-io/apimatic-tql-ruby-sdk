
# Assignment Response

Acknowledgement that the assignment was recorded.

*This model accepts additional fields of type Object.*

## Structure

`AssignmentResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `assignment_id` | `UUID \| String` | Optional | System-generated unique identifier for this assignment record. |
| `carrier` | [`Carrier1`](../../doc/models/carrier-1.md) | Optional | Carrier that was assigned/unassigned. |
| `status` | [`AssignmentStatus`](../../doc/models/assignment-status.md) | Optional | Whether the factoring company is assigned to or unassigned from the carrier. |
| `effective_date` | `Date` | Optional | The effective date that was recorded. |
| `recorded_at` | `DateTime` | Optional | UTC timestamp when TQL recorded this assignment. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "status": "Assigned",
  "effectiveDate": "2026-04-24",
  "assignmentId": "0000124e-0000-0000-0000-000000000000",
  "carrier": {
    "carrierName": "carrierName0",
    "mcNumber": "mcNumber0",
    "dotNumber": "dotNumber6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "recordedAt": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

