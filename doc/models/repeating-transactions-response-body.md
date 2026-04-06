
# Repeating Transactions Response Body

*This model accepts additional fields of type unknown.*

## Structure

`RepeatingTransactionsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `repeatingTransactions` | [`RepeatingTransactionResponse[] \| undefined`](../../doc/models/repeating-transaction-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "repeating_transactions": [
    {
      "account_guid": "account_guid4",
      "amount": 253.8,
      "description": "description8",
      "guid": "guid2",
      "member_guid": "member_guid2",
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

