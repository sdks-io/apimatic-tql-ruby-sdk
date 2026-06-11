
# Invoice Status

Processing and payment status of an invoice. The lifecycle typically flows: `Received` → `Validating` → `Processing` → `Approved` → `NotPaid` → `Paid`. Branches include `AwaitingDocuments`, `PendingExceptions`, and `Rejected`.

## Enumeration

`InvoiceStatus`

## Fields

| Name |
|  --- |
| `RECEIVED` |
| `VALIDATING` |
| `PROCESSING` |
| `AWAITINGDOCUMENTS` |
| `PENDINGEXCEPTIONS` |
| `APPROVED` |
| `NOTPAID` |
| `PAID` |
| `PARTIALLYPAID` |
| `COMPLETE` |
| `REJECTED` |

## Example

```
Received
```

