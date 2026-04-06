
# Budget Update Request Body

*This model accepts additional fields of type unknown.*

## Structure

`BudgetUpdateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `budget` | [`BudgetUpdateRequest \| undefined`](../../doc/models/budget-update-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "budget": {
    "amount": 48,
    "metadata": "metadata6",
    "skip_webhook": false,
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

