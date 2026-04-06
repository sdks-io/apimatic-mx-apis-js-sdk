
# Insight Response

*This model accepts additional fields of type unknown.*

## Structure

`InsightResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `activeAt` | `string \| null \| undefined` | Optional | The date and time when the insight was activated, represented in ISO 8601 format with a timestamp. |
| `clientGuid` | `string \| undefined` | Optional | The unique identifier for the client associated with the insight. Defined by MX. |
| `createdAt` | `string \| null \| undefined` | Optional | The date and time the insight was created, represented in ISO 8601 format with a timestamp. |
| `ctaClickedAt` | `string \| null \| undefined` | Optional | The date and time when a call-to-action was clicked, represented in ISO 8601 format with a timestamp. |
| `description` | `string \| null \| undefined` | Optional | The human-readable information being delivered to the end user. |
| `guid` | `string \| null \| undefined` | Optional | The unique identifier for the `insight`. Defined by MX. |
| `hasAssociatedAccounts` | `boolean \| null \| undefined` | Optional | Indicates whether there are accounts associated with the insight. |
| `hasAssociatedCategories` | `boolean \| null \| undefined` | Optional | Indicates whether there are categories associated with the insight. |
| `hasAssociatedMerchants` | `boolean \| null \| undefined` | Optional | Indicates whether there are merchants associated with the insight. |
| `hasAssociatedScheduledPayments` | `boolean \| null \| undefined` | Optional | Indicates whether there are scheduled payments associated with the insight. |
| `hasAssociatedTransactions` | `boolean \| null \| undefined` | Optional | Indicates whether there are transactions associated with the insight. |
| `hasBeenDisplayed` | `boolean \| null \| undefined` | Optional | Indicates whether the insight has been shown to the end user. |
| `isDismissed` | `boolean \| null \| undefined` | Optional | Indicates whether the insight has been dismissed by the user. |
| `microCallToAction` | `string \| null \| undefined` | Optional | A short call-to-action text for prompting user engagement. |
| `microDescription` | `string \| null \| undefined` | Optional | A shorter version (300 characters or less) of `description`. This is the insight's description we display to the end user in the Micro Widget |
| `microTitle` | `string \| null \| undefined` | Optional | A shorter version (60 characters or less) of `title`. This is the insight's title we display to the end user in the Micro Widget. For example, `Price Increase` or `Paycheck Deposit`. |
| `template` | `string \| null \| undefined` | Optional | A short label for the type of `insight` being delivered, for example, `SubscriptionPriceIncrease` or `MonthlyCategoryTotal`. |
| `title` | `string \| null \| undefined` | Optional | The title for the specific `insight`, for example, `Price Increase` or `Paycheck Deposit`. |
| `updatedAt` | `string \| null \| undefined` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `userGuid` | `string \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `userId` | `string \| undefined` | Optional | The unique partner-defined identifier for the user. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "active_at": "01/07/2022 12:00:00",
  "client_guid": "CLT-abcd-1234",
  "created_at": "02/13/2025 18:08:00",
  "cta_clicked_at": "01/13/2022 18:13:51",
  "description": "Gold's Gym charged you $36.71 more this month than normal. Did you upgrade your service?",
  "guid": "BET-abcd-1234",
  "has_associated_accounts": false,
  "has_associated_categories": false,
  "has_associated_merchants": false,
  "has_associated_scheduled_payments": false,
  "has_associated_transactions": true,
  "has_been_displayed": true,
  "is_dismissed": false,
  "micro_call_to_action": "Learn more",
  "micro_description": "Netflix charged you $5.00 more this month than normal.",
  "micro_title": "Price Increase",
  "template": "SubscriptionPriceIncrease",
  "title": "Price increase",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "user_id": "u-1234",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

