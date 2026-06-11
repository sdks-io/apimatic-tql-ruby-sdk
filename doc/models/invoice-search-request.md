
# Invoice Search Request

Search filters and pagination for querying invoices. All filter fields are optional — omit a filter to match all values for that field.

**AND across fields, OR within arrays.** When multiple fields are supplied, all must match (AND). When an array-valued field (like `status`) contains multiple values, a match on *any* value satisfies that field (OR).

*This model accepts additional fields of type Object.*

## Structure

`InvoiceSearchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `Integer` | Required | 1-based page number.<br><br>**Constraints**: `>= 1` |
| `page_size` | `Integer` | Required | Number of results per page (max 100).<br><br>**Constraints**: `>= 1`, `<= 100` |
| `load_numbers` | `Array[String]` | Optional | Filter by one or more TQL load numbers (exact match, OR within the array). |
| `invoice_numbers` | `Array[String]` | Optional | Filter by one or more factoring company invoice numbers (exact match, OR within the array). |
| `statuses` | [`Array[InvoiceStatus]`](../../doc/models/invoice-status.md) | Optional | Filter by one or more invoice statuses (OR within the array). |
| `carrier_names` | `Array[String]` | Optional | Filter by one or more carrier names (partial match, OR within the array). |
| `carrier_dot_numbers` | `Array[String]` | Optional | Filter by one or more USDOT numbers (exact match, OR within the array). |
| `carrier_mc_numbers` | `Array[String]` | Optional | Filter by one or more Motor Carrier (MC) numbers (exact match, OR within the array). |
| `last_updated_after` | `DateTime` | Optional | Only return invoices whose `lastUpdatedAt` is on or after this UTC timestamp. |
| `last_updated_before` | `DateTime` | Optional | Only return invoices whose `lastUpdatedAt` is before this UTC timestamp. |
| `received_after` | `DateTime` | Optional | Only return invoices received on or after this UTC timestamp. |
| `received_before` | `DateTime` | Optional | Only return invoices received before this UTC timestamp. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "page": 1,
  "pageSize": 25,
  "loadNumbers": [
    "LD-2026-00142",
    "LD-2026-00143"
  ],
  "invoiceNumbers": [
    "FC-INV-2026-00987"
  ],
  "statuses": [
    "Approved",
    "PendingExceptions"
  ],
  "carrierNames": [
    "Swift",
    "Werner"
  ],
  "carrierDotNumbers": [
    "3736800",
    "7654321"
  ],
  "carrierMcNumbers": [
    "MC-654321",
    "MC-123456"
  ],
  "lastUpdatedAfter": "04/03/2026 00:00:00",
  "lastUpdatedBefore": "04/04/2026 00:00:00",
  "receivedAfter": "03/01/2026 00:00:00",
  "receivedBefore": "04/01/2026 00:00:00",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

