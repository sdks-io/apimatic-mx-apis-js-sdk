
# Account Response Body

*This model accepts additional fields of type unknown.*

## Structure

`AccountResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account` | [`AccountResponse \| undefined`](../../doc/models/account-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account": {
    "account_number": "account_number0",
    "account_ownership": "UNKNOWN",
    "annuity_policy_to_date": "annuity_policy_to_date8",
    "annuity_provider": "annuity_provider0",
    "annuity_term_year": 94,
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

