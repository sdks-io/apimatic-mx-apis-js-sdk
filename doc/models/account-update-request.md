
# Account Update Request

*This model accepts additional fields of type unknown.*

## Structure

`AccountUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountSubtype` | `string \| null \| undefined` | Optional | Can only be updated for manual accounts. |
| `accountType` | [`AccountType \| null \| undefined`](../../doc/models/account-type.md) | Optional | The type of account. Some account types may include subtypes. |
| `apr` | `number \| null \| undefined` | Optional | Can only be updated for manual accounts. The annual percentage rate associated with the `account`. |
| `apy` | `number \| undefined` | Optional | Can only be updated for manual accounts. The annual percentage yield associated with the `account`. |
| `availableBalance` | `number \| undefined` | Optional | Can only be updated for manual accounts.<br><br>The balance that is available for use in asset accounts like checking and savings. |
| `balance` | `number \| undefined` | Optional | Can only be updated for manual accounts. The current balance of the account. |
| `cashSurrenderValue` | `number \| undefined` | Optional | Can only be updated for manual accounts. The sum of money paid to the policyholder or annuity holder in the event the policy is voluntarily terminated before it matures, or the insured event occurs. |
| `creditLimit` | `number \| null \| undefined` | Optional | Can only be updated for manual accounts. The credit limit associated with the `account`. |
| `currencyCode` | `string \| null \| undefined` | Optional | Can only be updated for manual accounts. The three-character ISO 4217 currency code, for example, `USD`. |
| `deathBenefit` | `number \| undefined` | Optional | Can only be updated for manual accounts. The amount paid to the beneficiary of the account upon death of the account owner. |
| `interestRate` | `number \| undefined` | Optional | Can only be updated for manual accounts. |
| `isBusiness` | `boolean \| undefined` | Optional | Can be updated for manual accounts and aggregated accounts. |
| `isClosed` | `boolean \| undefined` | Optional | Can only be updated for manual accounts. |
| `isHidden` | `boolean \| undefined` | Optional | Can be updated for manual accounts and aggregated accounts. |
| `loanAmount` | `number \| undefined` | Optional | Can only be updated for manual accounts. |
| `metadata` | `string \| undefined` | Optional | Can only be updated for manual accounts. |
| `name` | `string \| undefined` | Optional | Can only be updated for manual accounts. |
| `nickname` | `string \| undefined` | Optional | Can only be updated for manual accounts. |
| `originalBalance` | `number \| undefined` | Optional | Can only be updated for manual accounts. |
| `propertyType` | `string \| undefined` | Optional | Can only be updated for manual accounts. |
| `skipWebhook` | `boolean \| undefined` | Optional | If set to `true`, prevents sending an account webhook for the update if that webhook type is enabled for you. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_subtype": "PERSONAL",
  "account_type": "CHECKING",
  "apr": 5.25,
  "apy": 2.35,
  "available_balance": 1000.0,
  "balance": 1000,
  "cash_surrender_value": 1000,
  "credit_limit": 5000,
  "currency_code": "USD",
  "death_benefit": 1000,
  "interest_rate": 1,
  "is_business": false,
  "is_closed": false,
  "is_hidden": false,
  "loan_amount": 1000,
  "metadata": "some metadata",
  "name": "Test account 2",
  "nickname": "Swiss Account",
  "original_balance": 10,
  "property_type": "VEHICLE",
  "skip_webhook": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

