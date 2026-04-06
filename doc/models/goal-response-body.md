
# Goal Response Body

*This model accepts additional fields of type unknown.*

## Structure

`GoalResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `goal` | [`GoalResponse \| undefined`](../../doc/models/goal-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "goal": {
    "account_guid": "account_guid8",
    "amount": 37.24,
    "completed_at": "completed_at4",
    "current_amount": 130.02,
    "goal_type_name": "SAVE_AMOUNT",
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

