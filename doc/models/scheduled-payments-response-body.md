
# Scheduled Payments Response Body

*This model accepts additional fields of type unknown.*

## Structure

`ScheduledPaymentsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `scheduledPayments` | [`ScheduledPaymentResponse[] \| undefined`](../../doc/models/scheduled-payment-response.md) | Optional | - |
| `pagination` | [`PaginationResponse \| undefined`](../../doc/models/pagination-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "scheduled_payments": [
    {
      "amount": 56.72,
      "created_at": "created_at8",
      "description": "description0",
      "guid": "guid4",
      "is_completed": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "amount": 56.72,
      "created_at": "created_at8",
      "description": "description0",
      "guid": "guid4",
      "is_completed": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "pagination": {
    "current_page": 76,
    "per_page": 54,
    "total_entries": 184,
    "total_pages": 88,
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

