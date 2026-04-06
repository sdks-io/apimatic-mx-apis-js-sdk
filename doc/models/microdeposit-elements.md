
# Microdeposit Elements

*This model accepts additional fields of type unknown.*

## Structure

`MicrodepositElements`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountName` | `string \| undefined` | Optional | The human-readable name for the account. |
| `accountNumber` | `string` | Required | The account number associated with the account. This will typically be a masked or partial account number. |
| `accountType` | [`AccountType \| null`](../../doc/models/account-type.md) | Required | The type of account. Some account types may include subtypes. |
| `email` | `string \| undefined` | Optional | The email address associated with the account. |
| `firstName` | `string \| undefined` | Optional | The account owner's first name. This may also include a middle name. This field will be `null` unless name splitting has been enabled. Contact MX to have this feature enabled. |
| `lastName` | `string \| undefined` | Optional | The last name of the account holder. |
| `routingNumber` | `string` | Required | The routing number for the `account`. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_name": "My test account",
  "account_number": "3331261",
  "account_type": "CHECKING",
  "email": "example@example.com",
  "first_name": "Josh",
  "last_name": "Grobanne",
  "routing_number": "091000019",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

