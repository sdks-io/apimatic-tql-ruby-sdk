
# Invoice

An invoice object. Properties are organized into logical groups: invoice-level fields at the top, with nested `carrier`, `load`, `payment`, and `documents` objects.

*This model accepts additional fields of type Object.*

## Structure

`Invoice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `uri` | `String` | Optional | Direct URI to retrieve the full invoice status via GET. |
| `invoice_number` | `String` | Optional | The factoring company's invoice number. |
| `factoring_company_name` | `String` | Optional | Name of the factoring company that submitted this invoice. |
| `factoring_company_id` | `String` | Optional | Identifier of the factoring company, if provided during submission. |
| `status` | [`InvoiceStatus`](../../doc/models/invoice-status.md) | Optional | Processing and payment status of an invoice. The lifecycle typically flows: `Received` → `Validating` → `Processing` → `Approved` → `NotPaid` → `Paid`. Branches include `AwaitingDocuments`, `PendingExceptions`, and `Rejected`. |
| `submitted_at` | `DateTime` | Optional | UTC timestamp when the invoice was originally submitted. |
| `last_updated_at` | `DateTime` | Optional | UTC timestamp of the most recent update to this invoice. |
| `has_claim` | `TrueClass \| FalseClass` | Optional | Whether a cargo claim has been filed against this invoice. |
| `carrier` | [`Carrier`](../../doc/models/carrier.md) | Optional | Carrier details associated with this invoice. |
| `load` | [`Load`](../../doc/models/load.md) | Optional | TQL load details associated with this invoice. |
| `payment` | [`Payment`](../../doc/models/payment.md) | Optional | Payment and billing details for this invoice. |
| `documents` | [`Array[Document]`](../../doc/models/document.md) | Optional | List of documents associated with this invoice. Each entry includes the document ID and its document type. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "uri": "https://api.example.com/api/invoices/FC-INV-2026-00987",
  "invoiceNumber": "FC-INV-2026-00987",
  "factoringCompanyName": "OTR Capital",
  "factoringCompanyId": "OTRCAP-001",
  "status": "Received",
  "submittedAt": "01/19/2026 14:22:00",
  "lastUpdatedAt": "04/02/2026 14:30:00",
  "hasClaim": false,
  "documents": [
    {
      "documentId": "d1e2f3a4-b5c6-7890-abcd-ef1234567890",
      "documentType": "BillOfLading"
    },
    {
      "documentId": "a9b8c7d6-e5f4-3210-fedc-ba0987654321",
      "documentType": "ProofOfDelivery"
    },
    {
      "documentId": "f0e1d2c3-b4a5-6789-0123-456789abcdef",
      "documentType": "RateConfirmation"
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

