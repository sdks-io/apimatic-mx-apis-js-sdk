
# Update Goal Request Body

*This model accepts additional fields of type unknown.*

## Structure

`UpdateGoalRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `goal` | [`UpdateGoalRequest \| undefined`](../../doc/models/update-goal-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "goal": {
    "account_guid": "account_guid8",
    "amount": 37.24,
    "goal_type_name": "SAVE_AMOUNT",
    "meta_type_name": "meta_type_name6",
    "name": "name2",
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

