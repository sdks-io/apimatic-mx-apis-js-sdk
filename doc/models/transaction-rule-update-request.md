
# Transaction Rule Update Request

*This model accepts additional fields of type unknown.*

## Structure

`TransactionRuleUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `categoryGuid` | `string \| null \| undefined` | Optional | The unique identifier for the category. Defined by MX. |
| `description` | `string \| undefined` | Optional | The matched transaction's `description` will be updated to the string provided here. |
| `matchDescription` | `string \| undefined` | Optional | A string used to find a transaction to which the rule will be applied. Transaction matching is based on a comparison of `match_description` to a transaction's cleansed description. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "description": "Wal-mart food storage",
  "match_description": "Wal-mart",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

