
# Monthly Cash Flow Profile Request Body

*This model accepts additional fields of type unknown.*

## Structure

`MonthlyCashFlowProfileRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `monthlyCashFlowProfile` | [`MonthlyCashFlowProfileRequest \| undefined`](../../doc/models/monthly-cash-flow-profile-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "monthly_cash_flow_profile": {
    "goals_contribution": 165.46,
    "uses_estimated_goals_contribution": false,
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

