
# Navix Webhook Request

## Structure

`NavixWebhookRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID \| String` | Optional | - |
| `type` | [`NavixWebhookEventType`](../../doc/models/navix-webhook-event-type.md) | Optional | - |
| `time` | `DateTime` | Optional | - |
| `data` | `String` | Optional | - |

## Example

```ruby
navix_webhook_request = NavixWebhookRequest.new(
  id: '000005de-0000-0000-0000-000000000000',
  type: NavixWebhookEventType::INVOICE_APPROVED,
  time: DateTimeHelper.from_rfc3339('2016-03-13T12:52:32.123Z'),
  data: 'data2'
)
```

