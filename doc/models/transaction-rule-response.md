
# Transaction Rule Response

*This model accepts additional fields of type unknown.*

## Structure

`TransactionRuleResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `categoryGuid` | `string \| null \| undefined` | Optional | The unique identifier for the category. Defined by MX. |
| `createdAt` | `string \| null \| undefined` | Optional | The date and time the resource was created, represented in ISO 8601 format with a timestamp. |
| `description` | `string \| null \| undefined` | Optional | The matched transaction's `description` will be updated to the string provided here. |
| `guid` | `string \| null \| undefined` | Optional | A unique identifier for the `transaction_rule`. Defined by MX. |
| `matchDescription` | `string \| null \| undefined` | Optional | A string used to find a transaction to which the rule will be applied. Transaction matching is based on a comparison of `match_description` to a transaction's cleansed description. |
| `updatedAt` | `string \| null \| undefined` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `userGuid` | `string \| null \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "created_at": "02/13/2025 18:08:00",
  "description": "Wal-mart food storage",
  "guid": "TXR-a080e0f9-a2d4-4d6f-9e03-672cc357a4d3",
  "match_description": "Wal-mart",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

