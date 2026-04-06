
# Account Create Request

*This model accepts additional fields of type unknown.*

## Structure

`AccountCreateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountSubtype` | `string \| null \| undefined` | Optional | The account's subtype, for example, `PLAN_401_K`, `MONEY_MARKET`, or `HOME_EQUITY`. Each subtype belongs to an account `type`. For a full list of account subtypes and types, see [Accounts](/api-reference/platform-api/reference/account-types). |
| `accountType` | [`AccountType \| null`](../../doc/models/account-type.md) | Required | The type of account. Some account types may include subtypes. |
| `apr` | `number \| undefined` | Optional | The annual percentage rate associated with the `account`. |
| `apy` | `number \| undefined` | Optional | The annual percentage yield associated with the `account`. |
| `availableBalance` | `number \| undefined` | Optional | The balance that is available for use in asset accounts like checking and savings.<br><br>`PENDING` transactions are typically (not always) taken into account with the available balance.<br><br>`available_balance` will usually be a positive value for all account types, determined in the same way as the balance field. |
| `balance` | `number \| undefined` | Optional | The current balance of the account.<br><br>`PENDING` transactions are typically not taken into account with the current balance, but this may not always be the case.<br><br>The balance will usually be a positive value for all account types. Asset-type accounts (`CHECKING`, `SAVINGS`, `INVESTMENT`) may have a negative balance if they are in overdraft.<br><br>Debt-type accounts (`CREDIT_CARD`, `LOAN`, `LINE_OF_CREDIT`, `MORTGAGE`) may have a negative balance if they are overpaid. |
| `cashSurrenderValue` | `number \| undefined` | Optional | The sum of money paid to the policyholder or annuity holder in the event the policy is voluntarily terminated before it matures, or the insured event occurs. |
| `creditLimit` | `number \| undefined` | Optional | The credit limit associated with the `account`. |
| `currencyCode` | `string \| null \| undefined` | Optional | The three-character ISO 4217 currency code, for example, `USD`. |
| `deathBenefit` | `number \| undefined` | Optional | The amount paid to the beneficiary of the account upon death of the account owner. |
| `interestRate` | `number \| undefined` | Optional | The interest rate associated with the account. |
| `isBusiness` | `boolean \| undefined` | Optional | Indicates whether the account is a business account. |
| `isClosed` | `boolean \| undefined` | Optional | Indicates whether an account has been closed. Closed accounts will no longer update balance or transaction information. |
| `isHidden` | `boolean \| undefined` | Optional | Indicates whether the account is hidden. Hidden accounts can still have an active balance and receive transactions. Defaults to `false`. |
| `loanAmount` | `number \| undefined` | Optional | The amount of the loan associated with the `account`. |
| `metadata` | `string \| undefined` | Optional | Additional information you can store about the `account`. |
| `name` | `string` | Required | The human-readable name for the `account`. |
| `nickname` | `string \| undefined` | Optional | An alternate name for the `account`. |
| `originalBalance` | `number \| undefined` | Optional | The original balance associated with the `account`. This will always be positive. |
| `propertyType` | [`PropertyType \| undefined`](../../doc/models/property-type.md) | Optional | Subtype if the account type is `PROPERTY`. This field should be ignored unless the type is set to `PROPERTY`. |
| `skipWebhook` | `boolean \| undefined` | Optional | If set to `true`, prevents sending an account webhook for the update if that webhook type is enabled for you. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_subtype": "CHECKING",
  "account_type": "CHECKING",
  "apr": 1.0,
  "apy": 2.35,
  "available_balance": 1000.0,
  "balance": 1000.0,
  "cash_surrender_value": 1000,
  "credit_limit": 100,
  "currency_code": "USD",
  "death_benefit": 1000,
  "interest_rate": 3.25,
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

