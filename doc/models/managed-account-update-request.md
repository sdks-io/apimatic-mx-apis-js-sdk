
# Managed Account Update Request

*This model accepts additional fields of type unknown.*

## Structure

`ManagedAccountUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountNumber` | `string \| undefined` | Optional | The account number associated with the account. This will typically be a masked or partial account number. |
| `apr` | `number \| undefined` | Optional | The annual percentage rate associated with the `account`. |
| `apy` | `number \| undefined` | Optional | The annual percentage yield associated with the `account`. |
| `availableBalance` | `number \| undefined` | Optional | The balance that is available for use in asset accounts like checking and savings.<br><br>`PENDING` transactions are typically (not always) taken into account with the available balance.<br><br>`available_balance` will usually be a positive value for all account types, determined in the same way as the balance field. |
| `availableCredit` | `number \| null \| undefined` | Optional | The amount of credit available for use in liability accounts like credit cards and lines of credit.<br><br>`PENDING` transactions are typically (not always) taken into account with available credit.<br><br>`available_credit` will usually be a positive value for all account types, determined in the same way as the `balance` field. |
| `balance` | `number \| null \| undefined` | Optional | The current balance of the account.<br><br>`PENDING` transactions are typically not taken into account with the current balance, but this may not always be the case.<br><br>The balance will usually be a positive value for all account types. Asset-type accounts (`CHECKING`, `SAVINGS`, `INVESTMENT`) may have a negative balance if they are in overdraft.<br><br>Debt-type accounts (`CREDIT_CARD`, `LOAN`, `LINE_OF_CREDIT`, `MORTGAGE`) may have a negative balance if they are overpaid. |
| `cashSurrenderValue` | `number \| undefined` | Optional | Can only be updated for manual accounts. The sum of money paid to the policyholder or annuity holder in the event the policy is voluntarily terminated before it matures, or the insured event occurs. |
| `creditLimit` | `number \| undefined` | Optional | The credit limit associated with the `account`. |
| `currencyCode` | `string \| null \| undefined` | Optional | The three-character ISO 4217 currency code, for example, `USD`. |
| `dayPaymentIsDue` | `number \| null \| undefined` | Optional | The day of the month the payment is due. For example, the 14th is passed as `14`. |
| `deathBenefit` | `number \| undefined` | Optional | The amount paid to the beneficiary of the account upon death of the account owner. |
| `id` | `string \| undefined` | Optional | The unique partner-defined identifier for the `account`. |
| `interestRate` | `number \| undefined` | Optional | The interest rate associated with the `account`. |
| `isClosed` | `boolean \| undefined` | Optional | Indicates whether an account has been closed. Closed accounts will no longer update balance or transaction information. |
| `isHidden` | `boolean \| undefined` | Optional | Indicates whether the account is hidden. Hidden accounts can still have an active balance and receive transactions. Defaults to `false`. |
| `lastPayment` | `number \| undefined` | Optional | The amount of the most recent payment on the `account`. |
| `lastPaymentAt` | `string \| undefined` | Optional | The date and time when the last payment was made, represented in ISO 8601 format with a timestamp. |
| `loanAmount` | `number \| undefined` | Optional | The amount of the loan associated with the `account`. |
| `maturesOn` | `string \| undefined` | Optional | The date on which the `account` matures. |
| `metadata` | `string \| undefined` | Optional | Additional information you can store about the `account`. |
| `minimumBalance` | `number \| undefined` | Optional | The minimum balance associated with the `account`. |
| `minimumPayment` | `number \| undefined` | Optional | The minimum payment required for an `account`. This can apply to any debt `account`. |
| `name` | `string \| undefined` | Optional | The name of the `account`. |
| `nickname` | `string \| undefined` | Optional | A short, informal name for the `account`. |
| `originalBalance` | `number \| undefined` | Optional | The original balance associated with the `account`. |
| `paymentDueAt` | `string \| undefined` | Optional | The date and time at which the next payment is due on the `account`. |
| `payoffBalance` | `number \| undefined` | Optional | The payoff balance for a debt account. This will normally be a positive number. |
| `routingNumber` | `string \| undefined` | Optional | The routing number for the `account`. |
| `startedOn` | `string \| undefined` | Optional | The date on which the loan from a debt account started. |
| `subtype` | `string \| undefined` | Optional | The account's subtype, e.g., `PLAN_401_K`, `MONEY_MARKET`, or `HOME_EQUITY`. |
| `type` | `string \| undefined` | Optional | The general or parent type of the `account`. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_number": "3331261",
  "apr": 5.25,
  "apy": 2.35,
  "available_balance": 1000.0,
  "available_credit": 4000.0,
  "balance": 1000,
  "cash_surrender_value": 1000,
  "credit_limit": 5000,
  "currency_code": "USD",
  "day_payment_is_due": 14,
  "death_benefit": 1000,
  "id": "1040434698",
  "interest_rate": 3.25,
  "is_closed": false,
  "is_hidden": false,
  "last_payment": 100,
  "last_payment_at": "10/13/2015 17:57:37",
  "loan_amount": 1000,
  "matures_on": "10/13/2015 17:57:37",
  "metadata": "some metadata",
  "minimum_balance": 100,
  "minimum_payment": 10,
  "name": "Test account 2",
  "nickname": "Swiss Account",
  "original_balance": 10,
  "payment_due_at": "10/13/2015 17:57:37",
  "payoff_balance": 10,
  "routing_number": "68899990000000",
  "started_on": "10/13/2015 17:57:37",
  "subtype": "NONE",
  "type": "SAVINGS",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

