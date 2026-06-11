
# Invoice Type

Indicates the purpose of the invoice being submitted.

- **Invoice** — A standard carrier invoice for freight services
  rendered on a load. This is the initial, primary billing
  submitted by the factoring company on behalf of the carrier.

- **BalanceDue** — A follow-up invoice for the remaining balance
  after a partial payment or short-pay on a previously submitted
  invoice. Use this type when the original invoice was paid at
  less than the full amount and the carrier is billing for the
  difference.

- **Supplemental** — An additional invoice for charges that were
  not included on the original invoice. Common examples include
  detention charges, lumper fees, or other accessorials
  discovered or finalized after the initial invoice was
  submitted.

## Enumeration

`InvoiceType`

## Fields

| Name |
|  --- |
| `INVOICE` |
| `BALANCEDUE` |
| `SUPPLEMENTAL` |

## Example

```
Invoice
```

