
# Repeating Transaction

*This model accepts additional fields of type unknown.*

## Structure

`RepeatingTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `repeatingTransactionType` | [`RepeatingTransactionType \| undefined`](../../doc/models/repeating-transaction-type.md) | Optional | The type of repeating transaction. |
| `recurrenceType` | [`RecurrenceType \| undefined`](../../doc/models/recurrence-type.md) | Optional | The recurrence type of the repeating transaction. |
| `guid` | `string \| undefined` | Optional | The unique identifier for the repeating transaction. Defined by MX. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "guid": "RPT-065b8b1d-826a-45ce-8487-60ca1510e72a",
  "repeating_transaction_type": "BILL",
  "recurrence_type": "EVERY_OTHER_WEEK",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

