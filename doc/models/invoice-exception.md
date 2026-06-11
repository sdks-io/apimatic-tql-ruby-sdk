
# Invoice Exception

A processing exception or discrepancy found during invoice validation.

*This model accepts additional fields of type Object.*

## Structure

`InvoiceException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `exception_id` | `UUID \| String` | Optional | Unique identifier for this exception. |
| `code` | `String` | Optional | Machine-readable exception code. |
| `severity` | [`ExceptionSeverity`](../../doc/models/exception-severity.md) | Optional | Severity level of a processing exception. |
| `message` | `String` | Optional | Human-readable description of the exception. |
| `field` | `String` | Optional | The field or area that triggered the exception, if applicable. |
| `created_at` | `DateTime` | Optional | When the exception was identified. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "code": "MISSING_BOL",
  "severity": "Error",
  "message": "Bill of Lading document has not been uploaded for this invoice.",
  "field": "documents",
  "exceptionId": "00000eaa-0000-0000-0000-000000000000",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

