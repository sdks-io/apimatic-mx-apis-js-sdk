
# Scheduled Payment Response

*This model accepts additional fields of type unknown.*

## Structure

`ScheduledPaymentResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `number \| undefined` | Optional | The monetary amount of the `transaction`. |
| `createdAt` | `string \| undefined` | Optional | The date and time the scheduled payment was created, represented in ISO 8601 format with a timestamp. |
| `description` | `string \| undefined` | Optional | A human-readable description of the `scheduled_payment`, for example, Power bill. |
| `guid` | `string \| undefined` | Optional | The unique identifier for the scheduled payment. Defined by MX. |
| `isCompleted` | `boolean \| undefined` | Optional | Indicates whether the `scheduled_payment` has been paid or not. This field is only applicable to one-time transactions. |
| `isRecurring` | `boolean \| undefined` | Optional | Deprecated. If required, reach out to MX to discuss an alternative. |
| `merchantGuid` | `string \| undefined` | Optional | The unique identifier for the merchant. Defined by MX. |
| `occursOn` | `string \| undefined` | Optional | The date on which the payment is scheduled to occur, given in ISO 8601 format without a timestamp. |
| `recurrenceDay` | `number \| undefined` | Optional | The day of the month where the next payment is expected to occur. |
| `recurrenceType` | `string \| undefined` | Optional | The type of recurrence schedule. |
| `transactionType` | [`TransactionType \| undefined`](../../doc/models/transaction-type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. |
| `updatedAt` | `string \| undefined` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `userGuid` | `string \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "created_at": "02/13/2025 18:08:00",
  "description": "Netflix",
  "guid": "SPA-c76e4a85-b2c4-4335-82b7-8f8b8f28c35a",
  "is_completed": false,
  "is_recurring": true,
  "merchant_guid": "MCH-b8a2624c-2176-59ec-c150-37854bc38aa8",
  "occurs_on": "2022-01-15",
  "recurrence_day": 15,
  "recurrence_type": "EVERY_MONTH",
  "transaction_type": "DEBIT",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

