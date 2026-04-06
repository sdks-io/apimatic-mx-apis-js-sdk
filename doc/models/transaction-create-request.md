
# Transaction Create Request

*This model accepts additional fields of type unknown.*

## Structure

`TransactionCreateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `number \| null` | Required | The monetary amount of the `transaction`. |
| `date` | `string` | Required | The date of the `transaction`. |
| `description` | `string` | Required | A human-readable version of the `original_description` field. Provided by MX. |
| `type` | [`Type`](../../doc/models/type.md) | Required | The type of transaction. Can be either `CREDIT` or `DEBIT`. |
| `categoryGuid` | `string \| null \| undefined` | Optional | The unique identifier for the category. Defined by MX. |
| `currencyCode` | `string \| null \| undefined` | Optional | The three-character ISO 4217 currency code, for example, `USD`. |
| `hasBeenViewed` | `boolean \| undefined` | Optional | Indicates whether the transaction has been viewed. |
| `isHidden` | `boolean \| undefined` | Optional | Indicates whether the account is hidden. Hidden accounts can still have an active balance and receive transactions. Defaults to `false`. |
| `isInternational` | `boolean \| undefined` | Optional | Indicates whether the transaction is international. If the data provider determines it isn't international then it will be `false`. It will be `null` if the data provider does not have this information. |
| `memo` | `string \| undefined` | Optional | A note about the transaction. |
| `metadata` | `string \| undefined` | Optional | Additional information you can store about the `transaction`. |
| `skipWebhook` | `boolean \| undefined` | Optional | When set to `true`, this parameter will prevent a webhook from being triggered by the request. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "date": "2016-10-06",
  "description": "Whole foods",
  "type": "DEBIT",
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "currency_code": "USD",
  "has_been_viewed": false,
  "is_hidden": false,
  "is_international": false,
  "memo": "This is a memo",
  "metadata": "some metadata",
  "skip_webhook": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

