
# Payment Account 1

*This model accepts additional fields of type unknown.*

## Structure

`PaymentAccount1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountGuid` | `string \| undefined` | Optional | The unique identifier for an account. Defined by MX. |
| `memberGuid` | `string \| undefined` | Optional | The unique identifier for the member. Defined by MX. |
| `userGuid` | `string \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `accountName` | `string \| undefined` | Optional | The human-readable name for the account. |
| `accountNumber` | `unknown \| undefined` | Optional | The banking account number associated with a particular account. |
| `accountType` | [`AccountType \| null \| undefined`](../../doc/models/account-type.md) | Optional | The type of account. Some account types may include subtypes. |
| `availableBalance` | `number \| undefined` | Optional | The balance that is available for use in asset accounts like checking and savings.<br><br>`PENDING` transactions are typically (not always) taken into account with the available balance.<br><br>`available_balance` will usually be a positive value for all account types, determined in the same way as the balance field. |
| `balance` | `number \| undefined` | Optional | The current balance of the account.<br><br>`PENDING` transactions are typically not taken into account with the current balance, but this may not always be the case.<br><br>The balance will usually be a positive value for all account types. Asset-type accounts (`CHECKING`, `SAVINGS`, `INVESTMENT`) may have a negative balance if they are in overdraft.<br><br>Debt-type accounts (`CREDIT_CARD`, `LOAN`, `LINE_OF_CREDIT`, `MORTGAGE`) may have a negative balance if they are overpaid. |
| `createdAt` | `string \| undefined` | Optional | The date and time the resource was created, represented in ISO 8601 format with a timestamp. |
| `routingNumber` | `unknown \| undefined` | Optional | The routing number for the `account`. |
| `transitNumber` | `unknown \| undefined` | Optional | The five-digit number identifying the branch of a Canadian financial institution. |
| `updatedAt` | `string \| null \| undefined` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "account_name": "My test account",
  "account_number": 6366816006,
  "account_type": "CHECKING",
  "available_balance": 1000,
  "balance": 1000,
  "created_at": "02/13/2025 18:08:00",
  "routing_number": 242722023,
  "updated_at": "02/13/2025 18:09:00",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

