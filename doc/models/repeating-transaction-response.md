
# Repeating Transaction Response

*This model accepts additional fields of type unknown.*

## Structure

`RepeatingTransactionResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountGuid` | `string \| undefined` | Optional | The unique identifier for an account. Defined by MX. |
| `amount` | `number \| null \| undefined` | Optional | The monetary amount of the `transaction`. |
| `description` | `string \| undefined` | Optional | Merchant or bill description. |
| `guid` | `string \| undefined` | Optional | The unique identifier for the repeating transaction. Defined by MX. |
| `memberGuid` | `string \| undefined` | Optional | The unique identifier for the member. Defined by MX. |
| `merchantGuid` | `string \| undefined` | Optional | The unique identifier for the merchant. Defined by MX. |
| `lastPostedDate` | `string \| undefined` | Optional | Last occurrence date. |
| `predictedOccursOn` | `string \| undefined` | Optional | Predicted next occurrence. |
| `recurrenceType` | `string \| undefined` | Optional | The frequency at which a transaction is expected to repeat based on historical patterns. See [Supported Recurrence Types](/api-reference/platform-api/reference/transactions-overview#supported-recurrence-types) for full list. This field appears on transaction endpoints where the optional query parameter is defined. |
| `userGuid` | `string \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `repeatingTransactionType` | [`RepeatingTransactionType \| undefined`](../../doc/models/repeating-transaction-type.md) | Optional | The type of repeating transaction. |
| `transactionType` | [`TransactionType \| undefined`](../../doc/models/transaction-type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "amount": 61.11,
  "description": "Dominion Energy",
  "guid": "RPT-a2264e1a-d2e6-41d9-88d2-2cfdf1143959",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "merchant_guid": "MCH-1b5d7e4d-fa29-95d1-fd0f-540b6f17d986",
  "last_posted_date": "2024-12-09",
  "predicted_occurs_on": "2025-01-09",
  "recurrence_type": "EVERY_MONTH",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

