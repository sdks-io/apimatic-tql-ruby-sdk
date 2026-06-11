
# Invoice Item Input

A physical line item on the invoice describing a commodity or handling unit being shipped. Items represent the freight itself — what was physically moved — as opposed to charges, which represent the monetary billing. Including item details enables freight audit and rate verification.

*This model accepts additional fields of type Object.*

## Structure

`InvoiceItemInput`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `item_id` | `String` | Required | Caller-assigned identifier for this item. Referenced by `ChargeInput.itemId` to link a charge to a specific item. |
| `description` | `String` | Optional | Free-text description of the commodity or goods. |
| `handling_unit` | `String` | Optional | Type of handling unit. Common values: Pallet, Drum, Bag, Barrels, Crates, Bundles, Pieces, Loose, Boxes, Cases, Carton, Totes. |
| `handling_unit_count` | `Integer` | Optional | Number of handling units for this line item. |
| `weight` | `Float` | Optional | Weight of this line item. |
| `weight_unit` | [`WeightUnit`](../../doc/models/weight-unit.md) | Optional | Unit of measure for `weight`. Typically LBS or KG.<br><br>**Default**: `WeightUnit::LBS` |
| `freight_class` | `Float` | Optional | NMFC freight class (e.g., 50, 55, 60, 65, 70, 77.5, 85, 92.5, 100, 110, 125, 150, 175, 200, 250, 300, 400, 500). Used for LTL rating and audit. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "itemId": "ITEM-001",
  "description": "500 cases of paper towels",
  "handlingUnit": "Pallet",
  "handlingUnitCount": 4,
  "weight": 2310.0,
  "weightUnit": "LBS",
  "freightClass": 100,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

