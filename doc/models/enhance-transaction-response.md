
# Enhance Transaction Response

*This model accepts additional fields of type unknown.*

## Structure

`EnhanceTransactionResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `number \| null \| undefined` | Optional | The monetary amount of the `transaction`. |
| `categorizedBy` | `number \| null \| undefined` | Optional | The method used to determine the category assigned to the transaction. |
| `category` | `string \| null \| undefined` | Optional | The category of the `transaction`. |
| `categoryGuid` | `string \| null \| undefined` | Optional | The unique identifier for the category. Defined by MX. |
| `describedBy` | `number \| null \| undefined` | Optional | The method used to describe the `transaction`. |
| `description` | `string \| null \| undefined` | Optional | A human-readable version of the `original_description` field. This is provided by the MX Platform. |
| `extendedTransactionType` | `string \| null \| undefined` | Optional | The transaction type assigned by the partner. |
| `id` | `string \| null \| undefined` | Optional | The unique partner-defined identifier for the transaction. |
| `isBillPay` | `boolean \| null \| undefined` | Optional | Indicates whether the transaction is a bill payment. |
| `isDirectDeposit` | `boolean \| null \| undefined` | Optional | Indicates whether the transaction is a direct deposit. |
| `isExpense` | `boolean \| null \| undefined` | Optional | Indicates whether the transaction is an expense. |
| `isFee` | `boolean \| null \| undefined` | Optional | Indicates whether the transaction is a fee. |
| `isIncome` | `boolean \| null \| undefined` | Optional | Indicates whether the transaction is income. |
| `isInternational` | `boolean \| undefined` | Optional | Indicates whether the transaction is international. If the data provider determines it isn't international then it will be `false`. It will be `null` if the data provider does not have this information. |
| `isOverdraftFee` | `boolean \| null \| undefined` | Optional | Indicates whether the transaction is an overdraft fee. |
| `isPayrollAdvance` | `boolean \| null \| undefined` | Optional | Indicates whether the transaction is a payroll advance. |
| `isSubscription` | `boolean \| null \| undefined` | Optional | Indicates whether the transaction is a subscription payment. |
| `memo` | `string \| null \| undefined` | Optional | This field contains additional descriptive information about the `transaction`. |
| `merchantCategoryCode` | `number \| null \| undefined` | Optional | The ISO 18245 category code for the `transaction`. |
| `merchantGuid` | `string \| null \| undefined` | Optional | The unique identifier for the merchant associated with this `transaction`. Defined by MX. |
| `merchantLocationGuid` | `string \| null \| undefined` | Optional | The unique identifier for the `merchant_location` associated with this `transaction`. Defined by MX. |
| `originalDescription` | `string \| null \| undefined` | Optional | The original description of the `transaction` as provided by our data feed. |
| `topLevelCategoryGuid` | `string \| null \| undefined` | Optional | The unique identifier for the `top_level_category` associated with this `transaction`. Defined by MX. |
| `type` | [`Type \| null \| undefined`](../../doc/models/type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. |
| `userGuid` | `string \| null \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "categorized_by": 13,
  "category": "Paycheck",
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "described_by": 6,
  "description": "Uber",
  "extended_transaction_type": "partner_transaction_type",
  "id": "ID-123",
  "is_bill_pay": false,
  "is_direct_deposit": false,
  "is_expense": false,
  "is_fee": false,
  "is_income": false,
  "is_international": false,
  "is_overdraft_fee": false,
  "is_payroll_advance": false,
  "is_subscription": false,
  "memo": "Additional-information*on_transaction",
  "merchant_category_code": 4121,
  "merchant_guid": "MCH-14f25b63-ef47-a38e-b2b6-d02b280b6e4e",
  "merchant_location_guid": "MCL-00024e59-18b5-4d79-b879-2a7896726fea",
  "original_description": "ubr* pending.uber.com",
  "top_level_category_guid": "CAT-9588eaad-90a4-bb5c-66c8-1812503d0db8",
  "type": "DEBIT",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

