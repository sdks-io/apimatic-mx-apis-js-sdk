
# Spending Plan Account Response

*This model accepts additional fields of type unknown.*

## Structure

`SpendingPlanAccountResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountGuid` | `string \| undefined` | Optional | The unique identifier for an account. Defined by MX. |
| `clientGuid` | `string \| undefined` | Optional | The unique identifier for the client associated with the insight. Defined by MX. |
| `createdAt` | `string \| undefined` | Optional | The date and time the spending plan account was created, represented in ISO 8601 format with a timestamp. |
| `guid` | `string \| undefined` | Optional | The unique identifier for the spending plan account. Defined by MX. |
| `spendingPlanGuid` | `string \| undefined` | Optional | The unique identifier for the spending plan. Defined by MX. |
| `updatedAt` | `string \| undefined` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `userGuid` | `string \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "client_guid": "CLT-abcd-1234",
  "created_at": "02/13/2025 18:08:00",
  "guid": "SPA-c76e4a85-b2c4-4335-82b7-8f8b8f28c35a",
  "spending_plan_guid": "SPL-dbfe201d-c341-4bff-93c0-62a918d0b600",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

