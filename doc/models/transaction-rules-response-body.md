
# Transaction Rules Response Body

*This model accepts additional fields of type unknown.*

## Structure

`TransactionRulesResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactionRules` | [`TransactionRuleResponse[] \| undefined`](../../doc/models/transaction-rule-response.md) | Optional | - |
| `pagination` | [`PaginationResponse \| undefined`](../../doc/models/pagination-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "transaction_rules": [
    {
      "category_guid": "category_guid4",
      "created_at": "created_at8",
      "description": "description0",
      "guid": "guid4",
      "match_description": "match_description8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "pagination": {
    "current_page": 76,
    "per_page": 54,
    "total_entries": 184,
    "total_pages": 88,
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

