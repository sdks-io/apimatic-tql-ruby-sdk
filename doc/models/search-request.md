
# Search Request

## Structure

`SearchRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `carrier_dot_numbers` | `Array[String]` | Optional | - |
| `carrier_mc_numbers` | `Array[String]` | Optional | - |
| `carrier_names` | `Array[String]` | Optional | - |
| `invoice_numbers` | `Array[String]` | Optional | - |
| `last_updated_after` | `DateTime` | Optional | - |
| `last_updated_before` | `DateTime` | Optional | - |
| `load_numbers` | `Array[String]` | Optional | - |
| `page` | `Integer` | Optional | - |
| `page_size` | `Integer` | Optional | - |
| `received_after` | `DateTime` | Optional | - |
| `received_before` | `DateTime` | Optional | - |
| `statuses` | `Array[Integer]` | Optional | - |

## Example

```ruby
search_request = SearchRequest.new(
  carrier_dot_numbers: [
    'carrierDotNumbers3',
    'carrierDotNumbers2',
    'carrierDotNumbers1'
  ],
  carrier_mc_numbers: [
    'carrierMcNumbers0',
    'carrierMcNumbers1'
  ],
  carrier_names: [
    'carrierNames6'
  ],
  invoice_numbers: [
    'invoiceNumbers0',
    'invoiceNumbers1',
    'invoiceNumbers2'
  ],
  last_updated_after: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z')
)
```

