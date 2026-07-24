
# Invoice Issue

## Structure

`InvoiceIssue`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `String` | Optional | - |
| `created_at` | `DateTime` | Optional | - |
| `exception_id` | `UUID \| String` | Optional | - |
| `field` | `String` | Optional | - |
| `message` | `String` | Optional | - |
| `severity` | `Integer` | Optional | - |

## Example

```ruby
invoice_issue = InvoiceIssue.new(
  code: 'code6',
  created_at: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  exception_id: '000007d0-0000-0000-0000-000000000000',
  field: 'field8',
  message: 'message2'
)
```

