
# Budget Response

*This model accepts additional fields of type unknown.*

## Structure

`BudgetResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `number \| undefined` | Optional | A goal amount set by the user for a category's transaction total during a month. |
| `categoryGuid` | `string \| undefined` | Optional | The unique identifier for the category. Defined by MX. |
| `createdAt` | `string \| undefined` | Optional | The date and time the budget was created, represented in ISO 8601 format with a timestamp. |
| `guid` | `string \| undefined` | Optional | Unique identifier for the `budget`. Defined by MX. |
| `isExceeded` | `boolean \| undefined` | Optional | If the budget has been exceeded, this field will be true. Otherwise, this field will be false. |
| `isOffTrack` | `boolean \| undefined` | Optional | If the budget is off track, this field will be true. Otherwise, this field will be false. |
| `metadata` | `string \| null \| undefined` | Optional | Additional information you stored about the `budget`. |
| `name` | `string \| null \| undefined` | Optional | The name of the budget that is visible to the user (ie "Food", "Bills", "Entertainment", etc). |
| `offTrackPercentage` | `number \| null \| undefined` | Optional | The percentage amount of off track spending. (Deprecated). |
| `parentGuid` | `string \| null \| undefined` | Optional | Unique identifier for the parent budget. Defined by MX. |
| `percentSpent` | `number \| null \| undefined` | Optional | The percentage of a budget that has been spent during the current calendar month Calculated as the transaction total divided by the amount and then multiplied by 100.A value of zero will be returned when `amount` is zero. |
| `projectedSpending` | `number \| undefined` | Optional | The projected amount of spending for the budget. |
| `revision` | `number \| undefined` | Optional | The revision number of this budget record. |
| `transactionTotal` | `unknown \| undefined` | Optional | The cumulative amount of all transactions under the budget. |
| `updatedAt` | `unknown \| undefined` | Optional | Date and time the budget was updated, represented in ISO 8601 format with timestamp. |
| `userGuid` | `unknown \| undefined` | Optional | Unique identifier for the user. Defined by MX. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 153.0,
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "created_at": "02/13/2025 18:08:00",
  "guid": "BGT-6ca0e3ef-c65e-4655-8b5a-275a3c19c21d",
  "is_exceeded": true,
  "is_off_track": true,
  "metadata": "some metadata",
  "name": "Food & Dining",
  "percent_spent": 1276.34,
  "projected_spending": 3562.4,
  "revision": 561,
  "transaction_total": 1952.8,
  "updated_at": "06/14/2022 21:17:11",
  "user_guid": "USR-11141024-90b3-1bce-cac9-c06ced52ab4c",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

