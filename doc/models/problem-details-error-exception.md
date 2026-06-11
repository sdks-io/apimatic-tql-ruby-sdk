
# Problem Details Error Exception

[RFC 7807](https://datatracker.ietf.org/doc/html/rfc7807) Problem Details response returned for validation errors and other non-success outcomes.

*This model accepts additional fields of type Object.*

## Structure

`ProblemDetailsErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `title` | `String` | Optional | Short, human-readable summary of the problem type. |
| `status` | `Integer` | Optional | HTTP status code. |
| `detail` | `String` | Optional | Detailed, human-readable explanation specific to this occurrence. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "title": "Validation Error",
  "status": 400,
  "detail": "The 'loadNumber' field is required and was not provided.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

