
# Paged Response of Invoice

## Structure

`PagedResponseOfInvoice`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page_number` | `Integer` | Optional | - |
| `page_size` | `Integer` | Optional | **Constraints**: `>= 1`, `<= 1000` |
| `total_count` | `Integer` | Optional | - |
| `total_pages` | `Integer` | Optional | - |
| `results` | [`Array[Invoice]`](../../doc/models/invoice.md) | Optional | - |

## Example

```ruby
paged_response_of_invoice = PagedResponseOfInvoice.new(
  page_number: 14,
  page_size: 42,
  total_count: 98,
  total_pages: 194,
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
)
```

