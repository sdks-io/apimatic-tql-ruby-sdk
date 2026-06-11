
# Assignment Request

Request to assign or unassign a factoring company from a carrier. The carrier is identified by `carrier`. The `effectiveDate` indicates when the assignment or un-assignment took effect.

*This model accepts additional fields of type Object.*

## Structure

`AssignmentRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier` | [CarrierInput](../../doc/models/carrier-input.md) \| [CarrierInput1](../../doc/models/carrier-input-1.md) | Required | Carrier information for the invoiced shipment. At least one of `mcNumber` or `dotNumber` must be provided. |
| `status` | [`AssignmentStatus`](../../doc/models/assignment-status.md) | Required | Whether the factoring company is assigned to or unassigned from the carrier. |
| `effective_date` | `Date` | Required | The date the assignment or un-assignment took effect ("as of" date). [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) date format (YYYY-MM-DD). |
| `document` | [`Base64Document`](../../doc/models/base-64-document.md) | Optional | An optional document to include with the request, encoded as a base64 string. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "carrier": {
    "carrierName": "Swift Logistics LLC",
    "mcNumber": "MC-654321",
    "dotNumber": "7654321",
    "scac": "SWFT",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "status": "Assigned",
  "effectiveDate": "2026-04-24",
  "document": {
    "content": "content0",
    "fileName": "fileName0",
    "contentType": "contentType2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

