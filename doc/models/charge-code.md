
# Charge Code

Structured charge code identifying the type of charge and the standard or system it originates from. Allows carriers, factors, and industry standards to coexist on the same invoice.

*This model accepts additional fields of type Object.*

## Structure

`ChargeCode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `origin` | [`ChargeCodeOrigin`](../../doc/models/charge-code-origin.md) | Optional | Indicates the system or standard from which a charge code originates. Helps TQL normalize and map charge codes across different partners.<br><br>**Default**: `ChargeCodeOrigin::SAC` |
| `value` | `String` | Required | The charge code value. Interpretation depends on `origin`. For SAC origin, common values include: 400 (Line-haul), 420 (Fuel Surcharge), 430 (Detention — Loading), 431 (Detention — Unloading), 440 (Stop-off), 450 (Accessorial — General), 455 (Hazmat), 460 (Lumper Fee), 465 (TONU), 470 (Layover), 475/476 (Driver Assist), 480 (Re-delivery), 485 (Reconsignment), 490 (Residential), 495 (Inside Delivery), 500 (Liftgate), 505 (Limited Access), 510 (Over-dimension), 520 (Overweight), 530 (Reefer), 540 (Team Driver), 550 (Expedited), 560 (Border Crossing), 999 (Other). |
| `description` | `String` | Required | Human-readable description of the charge code. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "origin": "SAC",
  "value": "420",
  "description": "Fuel Surcharge",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

