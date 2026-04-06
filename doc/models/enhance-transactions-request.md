
# Enhance Transactions Request

*This model accepts additional fields of type unknown.*

## Structure

`EnhanceTransactionsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `number \| null \| undefined` | Optional | The monetary amount of the `transaction`. |
| `description` | `string` | Required | The description of the `transaction` to be enhanced. |
| `extendedTransactionType` | `string \| undefined` | Optional | The transaction type assigned by the partner. |
| `id` | `string` | Required | The unique partner-defined identifier for the `transaction`. |
| `memo` | `string \| undefined` | Optional | This field contains additional descriptive information about the `transaction`. |
| `merchantCategoryCode` | `number \| undefined` | Optional | The ISO 18245 category code for the `transaction`. |
| `type` | [`Type \| undefined`](../../doc/models/type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "description": "ubr* pending.uber.com",
  "extended_transaction_type": "partner_transaction_type",
  "id": "ID-123",
  "memo": "Additional-information*on_transaction",
  "merchant_category_code": 4121,
  "type": "DEBIT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

