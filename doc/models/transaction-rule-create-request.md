
# Transaction Rule Create Request

*This model accepts additional fields of type unknown.*

## Structure

`TransactionRuleCreateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `categoryGuid` | `string \| null` | Required | The unique identifier for the category. Defined by MX. |
| `description` | `string \| undefined` | Optional | - |
| `matchDescription` | `string` | Required | - |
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

