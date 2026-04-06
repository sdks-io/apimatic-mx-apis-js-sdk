
# Notification Response Body

*This model accepts additional fields of type unknown.*

## Structure

`NotificationResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `notification` | [`NotificationResponse \| undefined`](../../doc/models/notification-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "notification": {
    "channel": "EMAIL",
    "content": "content6",
    "created_at": "created_at0",
    "deep_link_guid": {
      "key1": "val1",
      "key2": "val2"
    },
    "delivered_at": {
      "key1": "val1",
      "key2": "val2"
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

