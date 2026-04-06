
# Managed Account Create Request Body

*This model accepts additional fields of type unknown.*

## Structure

`ManagedAccountCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account` | [`ManagedAccountCreateRequest \| undefined`](../../doc/models/managed-account-create-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account": {
    "account_number": "account_number0",
    "apr": 141.78,
    "apy": 30.58,
    "available_balance": 218.12,
    "available_credit": 34.14,
    "balance": 51.24,
    "id": "id0",
    "name": "name0",
    "type": "type0",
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

