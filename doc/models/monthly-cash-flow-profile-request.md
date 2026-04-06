
# Monthly Cash Flow Profile Request

*This model accepts additional fields of type unknown.*

## Structure

`MonthlyCashFlowProfileRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `goalsContribution` | `number \| undefined` | Optional | The monthly dollar amount allocated for goals. |
| `usesEstimatedGoalsContribution` | `boolean \| undefined` | Optional | Determines if the user uses estimated goals contribution. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "goals_contribution": 500.0,
  "uses_estimated_goals_contribution": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

