# Invoices

Submit, search, and query factoring company invoices. An invoice references a TQL load and includes carrier information, stop details, line-item charges, and reference numbers. Documents are submitted separately via the Documents endpoints.

```ruby
invoices_api = client.invoices
```

## Class Name

`InvoicesApi`

## Methods

* [Submit Invoice](../../doc/controllers/invoices.md#submit-invoice)
* [Get Invoice Status](../../doc/controllers/invoices.md#get-invoice-status)
* [Search Invoices](../../doc/controllers/invoices.md#search-invoices)


# Submit Invoice

Submit a factoring company invoice against a TQL load. The request must include the TQL load number, the factoring company's invoice number, carrier details, at least two stops (origin and destination), one or more charges, and at least one reference number.

The invoice is accepted asynchronously — a `202 Accepted` response is returned immediately with the generated invoice ID. Use `GET /api/invoices/{invoiceNumber}` to poll for processing completion and to retrieve any exceptions.

```ruby
def submit_invoice(body)
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SubmitInvoiceRequest`](../../doc/models/submit-invoice-request.md) | Body, Required | The factoring company invoice payload including TQL load number, factoring company invoice number, carrier information, stops, charges, reference numbers, and operational dates. |

## Requires scope

### bearerAuth

`Factoring.Write`

## Response Type

**202**: Invoice accepted for asynchronous processing. Returns the invoice number and a `receivedAt` timestamp.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`SubmitInvoiceResponse`](../../doc/models/submit-invoice-response.md).

## Example Usage

```ruby
body = SubmitInvoiceRequest.new(
  load_number: 'LD-2026-00142',
  invoice_number: 'FC-INV-2026-00987',
  carrier: CarrierInput.new(
    mc_number: 'MC-654321',
    carrier_name: 'Swift Logistics LLC',
    dot_number: '7654321',
    scac: 'SWFT'
  ),
  factoring_company: FactoringCompanyInput.new(
    company_name: 'OTR Capital',
    email: 'billing@otrcapital.com',
    phone: '+1-770-999-0000'
  ),
  stops: [
    StopInput.new(
      stop_type: StopType::PU,
      sequence: 1,
      location: Location.new(
        name: 'Acme Distribution Center',
        address: '4289 Ivy Lane',
        address2: 'Suite 200',
        city: 'Cincinnati',
        state: 'OH',
        postal_code: '45202',
        country: 'US'
      )
    )
  ],
  charges: [
    ChargeInput.new(
      charge_code: ChargeCode.new(
        value: '420',
        description: 'Fuel Surcharge',
        origin: ChargeCodeOrigin::SAC
      ),
      amount: 250,
      item_id: 'ITEM-001',
      currency: 'USD',
      external_id: 'CHG-FUEL-001'
    )
  ],
  reference_numbers: [
    ReferenceNumberInput.new(
      reference_type: ReferenceType::PRO,
      value: 'PRO-20260401-001'
    )
  ],
  invoice_date: Date.iso8601('2026-04-15'),
  type: InvoiceType::INVOICE,
  carrier_invoice_number: 'CARR-98765',
  invoice_due_date: Date.iso8601('2026-05-15'),
  payment_terms: 'Net30'
)

result = invoices_api.submit_invoice(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Validation error — the request body is missing required fields or contains invalid data. Review the `detail` field for specifics. | [`ProblemDetailsErrorException`](../../doc/models/problem-details-error-exception.md) |


# Get Invoice Status

Retrieve the current processing status of a previously submitted invoice. If processing is complete, the response indicates success. If there are outstanding exceptions (missing documents, charge discrepancies, data mismatches, etc.), they are listed in the `exceptions` array.

This endpoint also confirms whether data you submitted has been ingested — if `status` is `Received` or beyond, the data is in the system.

```ruby
def get_invoice_status(invoice_number)
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoice_number` | `String` | Template, Required | The factoring company's invoice number (provided when submitting via `POST /api/invoices`). |

## Requires scope

### bearerAuth

`Factoring.Read`

## Response Type

**200**: Invoice status retrieved successfully.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`InvoiceStatusResponse`](../../doc/models/invoice-status-response.md).

## Example Usage

```ruby
invoice_number = 'invoiceNumber0'

result = invoices_api.get_invoice_status(invoice_number)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 404 | Invoice not found — no invoice exists with the specified invoice number. | [`ProblemDetailsErrorException`](../../doc/models/problem-details-error-exception.md) |


# Search Invoices

Search for invoices using optional filter criteria. Returns a paginated list of invoice summaries including the invoice ID, a direct URI to retrieve full details, the factoring company invoice number, TQL load number, current status, and the last-updated timestamp.

**Scoping:** Results are automatically scoped to invoices submitted by the authenticated factoring company. You will only see invoices where *you* are the factor — you cannot query invoices submitted by other parties.

**Filter logic:** Filters use **AND** across different fields and **OR** within array-valued fields. For example, searching with `lastUpdatedAfter = 2026-04-03` **and** `statuses = [Approved, PendingExceptions]` returns invoices updated today that are in *either* `Approved` or `PendingExceptions` status.

This is a synchronous call — results are returned immediately.

```ruby
def search_invoices(body)
```

## Authentication

This endpoint requires [bearerAuth](../../doc/auth/oauth-2-client-credentials-grant.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`InvoiceSearchRequest`](../../doc/models/invoice-search-request.md) | Body, Required | Search filters and pagination parameters. All filter fields are optional — omit a field to skip that filter. Provide at least `page` and `pageSize` for pagination. |

## Requires scope

### bearerAuth

`Factoring.Read`

## Response Type

**200**: Paginated list of matching invoices.

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`InvoiceSearchResponse`](../../doc/models/invoice-search-response.md).

## Example Usage

```ruby
body = InvoiceSearchRequest.new(
  page: 1,
  page_size: 25,
  load_numbers: [
    'LD-2026-00142',
    'LD-2026-00143'
  ],
  invoice_numbers: [
    'FC-INV-2026-00987'
  ],
  statuses: [
    InvoiceStatus::APPROVED,
    InvoiceStatus::PENDINGEXCEPTIONS
  ],
  carrier_names: [
    'Swift',
    'Werner'
  ],
  carrier_dot_numbers: [
    '3736800',
    '7654321'
  ],
  carrier_mc_numbers: [
    'MC-654321',
    'MC-123456'
  ],
  last_updated_after: DateTimeHelper.from_rfc3339('04/03/2026 00:00:00'),
  last_updated_before: DateTimeHelper.from_rfc3339('04/04/2026 00:00:00'),
  received_after: DateTimeHelper.from_rfc3339('03/01/2026 00:00:00'),
  received_before: DateTimeHelper.from_rfc3339('04/01/2026 00:00:00')
)

result = invoices_api.search_invoices(body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Validation error — invalid filter criteria or pagination parameters. | [`ProblemDetailsErrorException`](../../doc/models/problem-details-error-exception.md) |

