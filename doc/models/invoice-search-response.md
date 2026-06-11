
# Invoice Search Response

Paginated list of invoice search results.

*This model accepts additional fields of type Object.*

## Structure

`InvoiceSearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `Integer` | Optional | Current page number. |
| `page_size` | `Integer` | Optional | Number of results per page. |
| `total_count` | `Integer` | Optional | Total number of invoices matching the search criteria. |
| `total_pages` | `Integer` | Optional | Total number of pages. |
| `results` | [`Array[Invoice]`](../../doc/models/invoice.md) | Optional | Invoices matching the search criteria for this page. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "page": 1,
  "pageSize": 25,
  "totalCount": 142,
  "totalPages": 6,
  "results": [
    {
      "uri": "uri0",
      "invoiceNumber": "invoiceNumber6",
      "factoringCompanyName": "factoringCompanyName8",
      "factoringCompanyId": "factoringCompanyId2",
      "status": "Complete",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "uri": "uri0",
      "invoiceNumber": "invoiceNumber6",
      "factoringCompanyName": "factoringCompanyName8",
      "factoringCompanyId": "factoringCompanyId2",
      "status": "Complete",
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

