
# Notification Request Body

*This model accepts additional fields of type unknown.*

## Structure

`NotificationRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `notification` | [`NotificationRequest \| undefined`](../../doc/models/notification-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "notification": {
    "content": "content6",
    "subject": "subject4",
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

