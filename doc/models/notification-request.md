
# Notification Request

*This model accepts additional fields of type unknown.*

## Structure

`NotificationRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `content` | `string` | Required | The main body of the notification text sent to the user. |
| `subject` | `string` | Required | The notification summary text. Usually the same text used for “in-app” or SMS notifications. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "content": "You're projected to spend $1,920.07 more than you've budgeted for Fees & Charges. You've already spent $325.67 of $716.00.",
  "subject": "Monthly Budget Report",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

