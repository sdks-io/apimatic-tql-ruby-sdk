
# Search Response

## Structure

`SearchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `data` | [`PagedResponseOfInvoice`](../../doc/models/paged-response-of-invoice.md) | Optional | - |
| `errors` | `Array[String]` | Optional | - |
| `is_success` | `TrueClass \| FalseClass` | Optional | - |

## Example

```ruby
search_response = SearchResponse.new(
  data: PagedResponseOfInvoice.new(
    page_number: 136,
    page_size: 164,
    total_count: 24,
    total_pages: 184,
    results: [
      Invoice.new(
        carrier: Carrier.new(
          carrier_name: 'carrierName0',
          dot_number: 'dotNumber6',
          mc_number: 'mcNumber0',
          scac: 'scac2'
        ),
        documents: [
          InvoiceDocument.new(
            document_id: '00000c0a-0000-0000-0000-000000000000',
            document_type: 26
          ),
          InvoiceDocument.new(
            document_id: '00000c0a-0000-0000-0000-000000000000',
            document_type: 26
          )
        ],
        factoring_company_id: 'factoringCompanyId2',
        factoring_company_name: 'factoringCompanyName8',
        has_claim: false
      ),
      Invoice.new(
        carrier: Carrier.new(
          carrier_name: 'carrierName0',
          dot_number: 'dotNumber6',
          mc_number: 'mcNumber0',
          scac: 'scac2'
        ),
        documents: [
          InvoiceDocument.new(
            document_id: '00000c0a-0000-0000-0000-000000000000',
            document_type: 26
          ),
          InvoiceDocument.new(
            document_id: '00000c0a-0000-0000-0000-000000000000',
            document_type: 26
          )
        ],
        factoring_company_id: 'factoringCompanyId2',
        factoring_company_name: 'factoringCompanyName8',
        has_claim: false
      )
    ]
  ),
  errors: [
    'errors7'
  ],
  is_success: false
)
```

