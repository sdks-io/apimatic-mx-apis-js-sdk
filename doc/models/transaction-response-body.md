
# Transaction Response Body

*This model accepts additional fields of type unknown.*

## Structure

`TransactionResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transaction` | [`TransactionResponse \| undefined`](../../doc/models/transaction-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "transaction": {
    "account_guid": "account_guid4",
    "account_id": "account_id0",
    "amount": 158.5,
    "category": "category6",
    "category_guid": "category_guid8",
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

