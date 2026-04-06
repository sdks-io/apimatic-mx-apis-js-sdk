
# Transaction Rule Create Request Body

*This model accepts additional fields of type unknown.*

## Structure

`TransactionRuleCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactionRule` | [`TransactionRuleCreateRequest \| undefined`](../../doc/models/transaction-rule-create-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "transaction_rule": {
    "category_guid": "category_guid4",
    "description": "description2",
    "match_description": "match_description0",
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

