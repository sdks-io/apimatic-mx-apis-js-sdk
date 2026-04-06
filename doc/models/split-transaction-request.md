
# Split Transaction Request

*This model accepts additional fields of type unknown.*

## Structure

`SplitTransactionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `number` | Required | The amount of money you want to recategorize. |
| `description` | `string \| undefined` | Optional | Description for the split transaction. |
| `categoryGuid` | `string \| null \| undefined` | Optional | The unique identifier for the category. |
| `memo` | `string \| undefined` | Optional | Memo for the split transaction |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "description": "Chevron Gas",
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "memo": "Chips and Soda",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

