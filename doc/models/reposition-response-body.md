
# Reposition Response Body

*This model accepts additional fields of type unknown.*

## Structure

`RepositionResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `goals` | [`GoalsResponse[] \| undefined`](../../doc/models/goals-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "goals": [
    {
      "account_guid": "account_guid6",
      "amount": 168.92,
      "current_amount": 5.7,
      "guid": "guid4",
      "goal_type_name": "SAVE_AMOUNT",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid6",
      "amount": 168.92,
      "current_amount": 5.7,
      "guid": "guid4",
      "goal_type_name": "SAVE_AMOUNT",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

