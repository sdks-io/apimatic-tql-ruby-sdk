
# Submit Invoice Request

Factoring company invoice submitted against a TQL load. Documents should be uploaded separately via `POST /api/documents`.

*This model accepts additional fields of type Object.*

## Structure

`SubmitInvoiceRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`InvoiceType`](../../doc/models/invoice-type.md) | Optional | Indicates the purpose of the invoice being submitted.<br><br>- **Invoice** — A standard carrier invoice for freight services<br>  rendered on a load. This is the initial, primary billing<br>  submitted by the factoring company on behalf of the carrier.<br><br>- **BalanceDue** — A follow-up invoice for the remaining balance<br>  after a partial payment or short-pay on a previously submitted<br>  invoice. Use this type when the original invoice was paid at<br>  less than the full amount and the carrier is billing for the<br>  difference.<br><br>- **Supplemental** — An additional invoice for charges that were<br>  not included on the original invoice. Common examples include<br>  detention charges, lumper fees, or other accessorials<br>  discovered or finalized after the initial invoice was<br>  submitted.<br><br>**Default**: `InvoiceType::INVOICE` |
| `load_number` | `String` | Required | The TQL load number this invoice is billed against. This is the load identifier assigned by TQL and must match an existing load in the TQL system. |
| `invoice_number` | `String` | Required | The factoring company's invoice number for this shipment. This is the primary identifier the factoring company uses to track this invoice. |
| `carrier_invoice_number` | `String` | Optional | The carrier's own invoice number, if different from the factoring company's invoice number. Optional. |
| `carrier` | [CarrierInput](../../doc/models/carrier-input.md) \| [CarrierInput1](../../doc/models/carrier-input-1.md) | Required | Carrier information for the invoiced shipment. At least one of `mcNumber` or `dotNumber` must be provided. |
| `factoring_company` | [`FactoringCompanyInput`](../../doc/models/factoring-company-input.md) | Required | Identifies the factoring company that purchased (bought out) the carrier's loads. |
| `stops` | [`Array[StopInput]`](../../doc/models/stop-input.md) | Required | Ordered list of stops for the invoiced shipment. Must include at least an origin and a destination.<br><br>**Constraints**: *Minimum Items*: `2` |
| `charges` | [`Array[ChargeInput]`](../../doc/models/charge-input.md) | Required | One or more carrier charge line items on this invoice.<br><br>**Constraints**: *Minimum Items*: `1` |
| `items` | [`Array[InvoiceItemInput]`](../../doc/models/invoice-item-input.md) | Optional | Physical line items describing the freight being shipped. Each item represents a distinct commodity or handling unit on the load — for example, 4 pallets of paper towels at 2,310 lbs, freight class 100. Items describe **what was moved**; charges describe **what you are billing**. These are independent concepts — charges are not linked to specific items. |
| `reference_numbers` | [`Array[ReferenceNumberInput]`](../../doc/models/reference-number-input.md) | Required | One or more reference numbers (PRO, PO, BOL, etc.) to cross-reference this invoice with the TQL load.<br><br>**Constraints**: *Minimum Items*: `1` |
| `invoice_date` | `Date` | Required | Date the invoice was generated or sent by the factoring company. [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) date format (YYYY-MM-DD). |
| `invoice_due_date` | `Date` | Optional | Date by which the invoice should be paid, if known. [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) date format (YYYY-MM-DD). |
| `payment_terms` | `String` | Optional | Invoice payment terms. Use `NetN` where N is the number of days until payment is due (0–365), or `Prepaid` for invoices paid in advance.<br><br>**Constraints**: *Pattern*: `^(Net([0-9]\|[1-9][0-9]\|[12][0-9]{2}\|3[0-5][0-9]\|36[0-5])\|Prepaid)$` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "Invoice",
  "loadNumber": "LD-2026-00142",
  "invoiceNumber": "FC-INV-2026-00987",
  "carrierInvoiceNumber": "CARR-98765",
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
  "factoringCompany": {
    "companyName": "OTR Capital",
    "email": "billing@otrcapital.com",
    "phone": "+1-770-999-0000",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "stops": [
    {
      "stopType": "PU",
      "sequence": 1,
      "location": {
        "name": "Acme Distribution Center",
        "address": "4289 Ivy Lane",
        "address2": "Suite 200",
        "city": "Cincinnati",
        "state": "OH",
        "postalCode": "45202",
        "country": "US",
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
  ],
  "charges": [
    {
      "chargeCode": {
        "origin": "SAC",
        "value": "420",
        "description": "Fuel Surcharge",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "amount": 250.0,
      "itemId": "ITEM-001",
      "currency": "USD",
      "externalId": "CHG-FUEL-001",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "referenceNumbers": [
    {
      "referenceType": "PRO",
      "value": "PRO-20260401-001",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "invoiceDate": "2026-04-15",
  "invoiceDueDate": "2026-05-15",
  "paymentTerms": "Net30",
  "items": [
    {
      "itemId": "itemId0",
      "description": "description2",
      "handlingUnit": "handlingUnit0",
      "handlingUnitCount": 168,
      "weight": 41.46,
      "weightUnit": "LBS",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

