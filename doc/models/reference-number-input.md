
# Reference Number Input

A reference number using [EDI 210](https://www.stedi.com/edi/x12/transaction-set/210) Reference Identification Qualifier codes to cross-reference the invoice with the TQL load.

*This model accepts additional fields of type Object.*

## Structure

`ReferenceNumberInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `reference_type` | [`ReferenceType`](../../doc/models/reference-type.md) | Required | Reference number qualifier. Values follow [EDI 210](https://www.stedi.com/edi/x12/transaction-set/210) / [ANSI X12](https://www.x12.org/) Reference Identification Qualifier codes. |
| `value` | `String` | Required | The reference number value. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "referenceType": "PRO",
  "value": "PRO-20260401-001",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

