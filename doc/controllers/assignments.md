# Assignments

Manage factoring company ↔ carrier assignments. A factoring company uses this endpoint to notify TQL that it has been assigned to (or unassigned from) a carrier, along with the effective date.

```ruby
assignments_api = client.assignments
```

## Class Name

`AssignmentsApi`


# Upsert Assignment

Notify TQL that a factoring company has been assigned to — or unassigned from — a carrier. The request is idempotent; sending the same carrier + status combination again is a no-op.

The `effectiveDate` field indicates the date the assignment or un-assignment took effect (i.e., the "as of" date).

**Load event webhooks:** Assigning a carrier also serves as a subscription to load event webhooks for that carrier. Once a carrier is assigned, TQL will begin pushing webhook notifications (e.g., Load Created, Load Dispatched, Load Delivered) for loads where that carrier is the assigned carrier. Unassigning the carrier stops these notifications. The webhook endpoint URL is configured during partner onboarding.

```ruby
def upsert_assignment(body)
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AssignmentRequest`](../../doc/models/assignment-request.md) | Body, Required | The carrier assignment payload including carrier identity, assignment status, and effective date. |

## Requires scope

### bearerAuth

`Factoring.Write`

## Response Type

**202**: Assignment accepted for processing.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`AssignmentResponse`](../../doc/models/assignment-response.md).

## Example Usage

```ruby
body = AssignmentRequest.new(
  carrier: CarrierInput.new(
    mc_number: 'MC-654321',
    carrier_name: 'Swift Logistics LLC',
    dot_number: '7654321',
    scac: 'SWFT'
  ),
  status: AssignmentStatus::ASSIGNED,
  effective_date: Date.iso8601('2026-04-24')
)

result = assignments_api.upsert_assignment(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Validation error — missing required fields or invalid data. | [`ProblemDetailsErrorException`](../../doc/models/problem-details-error-exception.md) |

