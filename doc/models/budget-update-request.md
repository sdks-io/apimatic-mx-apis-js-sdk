
# Budget Update Request

*This model accepts additional fields of type unknown.*

## Structure

`BudgetUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount` | `number \| undefined` | Optional | Amount of the budget. |
| `metadata` | `string \| undefined` | Optional | Additional information you can store on the `budget`. |
| `skipWebhook` | `boolean \| undefined` | Optional | When set to true, this parameter will prevent a webhook from being triggered by the request. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 1000,
  "metadata": "Additional information",
  "skip_webhook": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

