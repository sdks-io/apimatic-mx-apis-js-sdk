
# Monthly Cash Flow Response

*This model accepts additional fields of type unknown.*

## Structure

`MonthlyCashFlowResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `guid` | `string \| undefined` | Optional | Unique identifier for the monthly cash flow profile. Defined by MX. |
| `userGuid` | `string \| undefined` | Optional | Unique identifier for the user the monthly cash flow profile is attached to. Defined by MX. |
| `budgetedIncome` | `number \| undefined` | Optional | The amount of the budgeted income for the user. |
| `budgetedExpenses` | `number \| undefined` | Optional | The amount of the budgeted expenses for the user. |
| `goalsContribution` | `number \| undefined` | Optional | The monthly dollar amount allocated for goals. |
| `estimatedGoalsContribution` | `number \| null \| undefined` | Optional | The estimated monthly dollar amount allocated for goals calculated from income and budgets. |
| `usesEstimatedGoalsContribution` | `boolean \| undefined` | Optional | Indicates if the user uses estimated goals contribution. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "guid": "MCF-4e431124-4a29-abf9-f059-ab232ac14dbf",
  "user_guid": "USR-6c83f63c-efcc-0189-3f14-100f0bad378a",
  "budgeted_income": 5000.0,
  "budgeted_expenses": 3500.0,
  "goals_contribution": 500.0,
  "uses_estimated_goals_contribution": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

