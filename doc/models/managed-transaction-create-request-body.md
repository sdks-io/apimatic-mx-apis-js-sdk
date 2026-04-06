
# Managed Transaction Create Request Body

*This model accepts additional fields of type unknown.*

## Structure

`ManagedTransactionCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transaction` | [`ManagedTransactionCreateRequest \| undefined`](../../doc/models/managed-transaction-create-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "transaction": {
    "amount": "amount0",
    "category": "category6",
    "check_number_string": "check_number_string4",
    "currency_code": "currency_code4",
    "description": "description8",
    "id": "id8",
    "is_international": false,
    "posted_at": "posted_at2",
    "status": "POSTED",
    "transacted_at": "transacted_at8",
    "type": "CREDIT",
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

