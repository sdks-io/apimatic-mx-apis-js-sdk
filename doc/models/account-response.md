
# Account Response

*This model accepts additional fields of type unknown.*

## Structure

`AccountResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountNumber` | `string \| null \| undefined` | Optional | The account number associated with the account. This will typically be a masked or partial account number. |
| `accountOwnership` | [`AccountOwnership \| null \| undefined`](../../doc/models/account-ownership.md) | Optional | The type of ownership associated with the account. `NULL` is returned if not received in the data feed. |
| `annuityPolicyToDate` | `string \| null \| undefined` | Optional | The date until which the policy is in effect. |
| `annuityProvider` | `string \| null \| undefined` | Optional | The provider of the insurance policy. |
| `annuityTermYear` | `number \| null \| undefined` | Optional | The effective duration of an insurance policy (one year, five years, etc.). |
| `apr` | `number \| null \| undefined` | Optional | The annual percentage rate associated with the `account`. |
| `apy` | `number \| null \| undefined` | Optional | The annual percentage yield associated with the `account`. |
| `availableBalance` | `number \| null \| undefined` | Optional | The balance that is available for use in asset accounts like checking and savings.<br><br>`PENDING` transactions are typically (not always) taken into account with the available balance.<br><br>`available_balance` will usually be a positive value for all account types, determined in the same way as the balance field. |
| `availableCredit` | `number \| null \| undefined` | Optional | The amount of credit available for use in liability accounts like credit cards and lines of credit.<br><br>`PENDING` transactions are typically (not always) taken into account with available credit.<br><br>`available_credit` will usually be a positive value for all account types, determined in the same way as the `balance` field. |
| `balance` | `number \| null \| undefined` | Optional | The current balance of the account.<br><br>`PENDING` transactions are typically not taken into account with the current balance, but this may not always be the case.<br><br>The balance will usually be a positive value for all account types. Asset-type accounts (`CHECKING`, `SAVINGS`, `INVESTMENT`) may have a negative balance if they are in overdraft.<br><br>Debt-type accounts (`CREDIT_CARD`, `LOAN`, `LINE_OF_CREDIT`, `MORTGAGE`) may have a negative balance if they are overpaid. |
| `cashBalance` | `number \| null \| undefined` | Optional | The cash balance of the `account`. |
| `cashSurrenderValue` | `number \| null \| undefined` | Optional | The sum of money paid to the policyholder or annuity holder in the event the policy is voluntarily terminated before it matures, or the insured event occurs. |
| `createdAt` | `string \| undefined` | Optional | The date and time the account was created, represented in ISO 8601 format with a timestamp. |
| `creditLimit` | `number \| null \| undefined` | Optional | The credit limit associated with the `account`. |
| `currencyCode` | `string \| null \| undefined` | Optional | The three-character ISO 4217 currency code, for example, `USD`. |
| `dayPaymentIsDue` | `number \| null \| undefined` | Optional | The day of the month the payment is due. For example, the 14th is passed as `14`. |
| `deathBenefit` | `number \| null \| undefined` | Optional | The amount paid to the beneficiary of the account upon death of the account owner. |
| `federalInsuranceStatus` | [`FederalInsuranceStatus \| null \| undefined`](../../doc/models/federal-insurance-status.md) | Optional | The federal insurance status of the account. Indicates whether the account is insured by the FDIC (banks) or NCUA (credit unions).<br><br>Returns an integer (`UNKNOWN_INSURED` = 0, `INSURED` = 1, `NOT_INSURED` = 2). |
| `guid` | `string \| null \| undefined` | Optional | Unique identifier for the account. Defined by MX. |
| `id` | `string \| null \| undefined` | Optional | The unique partner-defined identifier for the account. |
| `importedAt` | `string \| null \| undefined` | Optional | The date and time at which the `account` was last successfully aggregated and received data. |
| `interestRate` | `number \| null \| undefined` | Optional | The interest rate associated with the account. |
| `institutionCode` | `string \| null \| undefined` | Optional | The code identifying a financial institution. |
| `insuredName` | `string \| null \| undefined` | Optional | The name of the insured person. |
| `isClosed` | `boolean \| undefined` | Optional | Indicates whether an account has been closed. Closed accounts will no longer update balance or transaction information. |
| `isHidden` | `boolean \| null \| undefined` | Optional | Indicates whether the account is hidden. Hidden accounts can still have an active balance and receive transactions. Defaults to `false`. |
| `isManual` | `boolean \| null \| undefined` | Optional | Indicates whether the transaction was manually created or belongs to a manual account. |
| `lastPayment` | `number \| null \| undefined` | Optional | The amount of the most recent payment on the `account`. |
| `lastPaymentAt` | `string \| null \| undefined` | Optional | The date and time when the last payment was made, represented in ISO 8601 format with a timestamp. |
| `loanAmount` | `number \| null \| undefined` | Optional | The amount of the loan associated with the `account`. |
| `marginBalance` | `number \| null \| undefined` | Optional | Represents the amount of debt the investor owes to the broker for the use of margin. It can be positive or negative, depending on the performance of the investments made with the borrowed funds. A positive margin balance indicates that the securities purchased on margin have increased in value, whereas a negative margin balance signifies that the securities have decreased in value. |
| `maturesOn` | `string \| null \| undefined` | Optional | The date on which the `account` matures. |
| `memberGuid` | `string \| null \| undefined` | Optional | The unique identifier for the member. Defined by MX. |
| `memberId` | `string \| null \| undefined` | Optional | The unique, partner-defined, identifier for the member associated with this `account`. |
| `memberIsManagedByUser` | `boolean \| null \| undefined` | Optional | This indicates whether the member is managed by the user or the MX partner. Members created with the managed member feature will have this field set to `false`. |
| `metadata` | `string \| null \| undefined` | Optional | Additional information you stored about the `account`. |
| `minimumBalance` | `number \| null \| undefined` | Optional | The minimum balance associated with the `account`. |
| `minimumPayment` | `number \| null \| undefined` | Optional | The minimum payment required for an account. This can apply to any debt account. |
| `name` | `string \| null \| undefined` | Optional | The human-readable name for the resource. |
| `nickname` | `string \| null \| undefined` | Optional | An alternate name for the `account`. |
| `originalBalance` | `number \| null \| undefined` | Optional | The original balance associated with the `account`. This will always be positive. |
| `payOutAmount` | `number \| null \| undefined` | Optional | The amount paid out to the insured individual or beneficiary under the conditions of the insurance policy. |
| `paymentDueAt` | `string \| null \| undefined` | Optional | The date and time at which the next payment is due on the `account`. |
| `payoffBalance` | `number \| null \| undefined` | Optional | The payoff balance for a debt `account`. This will normally be a positive number. |
| `premiumAmount` | `number \| null \| undefined` | Optional | The insurance policy's premium amount. |
| `propertyType` | [`PropertyType \| null \| undefined`](../../doc/models/property-type.md) | Optional | Subtype if the account type is `PROPERTY`. This field should be ignored unless the type is set to `PROPERTY`. |
| `routingNumber` | `string \| null \| undefined` | Optional | The routing number for the `account`. |
| `startedOn` | `string \| null \| undefined` | Optional | The date on which the loan from a debt account started. |
| `statementBalance` | `number \| null \| undefined` | Optional | The balance at the end of the account's last statement period. |
| `subtype` | `string \| null \| undefined` | Optional | The account's subtype, for example, `PLAN_401_K`, `MONEY_MARKET`, or `HOME_EQUITY`. Each subtype belongs to an account `type`. For a full list of account subtypes and types, see [Accounts](/api-reference/platform-api/reference/accounts). |
| `todayUglAmount` | `number \| null \| undefined` | Optional | The unrealized gain/loss amount for the day for the account. |
| `todayUglPercentage` | `number \| null \| undefined` | Optional | The unrealized gain/loss percentage for the date for the account. |
| `totalAccountValue` | `number \| null \| undefined` | Optional | The sum of the long and short positions, the sweep account and/or cash balance, and any margin debt associated with a particular account. This amount includes the market value of all positions held in the account and is reduced by any debit balance and the amount of short options positions that are "in the money". This may sum to a negative value, and it does not represent an account balance. |
| `totalAccountValueUgl` | `number \| null \| undefined` | Optional | The unrealized gains and losses represent the amount the account has gained or lost based on the purchase price. This is calculated by subtracting the purchase price from the current market value. It does not affect the account until the positions are sold and "realized". This may sum to a negative value, and it does not represent an account balance. |
| `type` | [`AccountType1 \| null \| undefined`](../../doc/models/account-type-1.md) | Optional | The type of account. Some account types may include subtypes. |
| `updatedAt` | `string \| null \| undefined` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `userGuid` | `string \| null \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `userId` | `string \| null \| undefined` | Optional | The unique partner-defined identifier for the user. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_number": "3331261",
  "account_ownership": "INDIVIDUAL",
  "annuity_policy_to_date": "2025-12-31",
  "annuity_provider": "Metlife",
  "annuity_term_year": 30,
  "apr": 1,
  "apy": 2.35,
  "available_balance": 1000,
  "available_credit": 4000,
  "balance": 1000,
  "cash_balance": 2500,
  "cash_surrender_value": 1000,
  "created_at": "02/13/2025 18:08:00",
  "credit_limit": 5000,
  "currency_code": "USD",
  "day_payment_is_due": 14,
  "death_benefit": 1000,
  "federal_insurance_status": "INSURED",
  "guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "id": "1040434698",
  "imported_at": "10/13/2015 17:57:37",
  "interest_rate": 3.25,
  "institution_code": "3af3685e-05d9-7060-359f-008d0755e993",
  "insured_name": "Tommy Shelby",
  "is_closed": false,
  "is_hidden": false,
  "is_manual": false,
  "last_payment": 100,
  "last_payment_at": "07/25/2023 17:14:46",
  "loan_amount": 1000,
  "margin_balance": 1000,
  "matures_on": "10/13/2015 17:57:37",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "member_id": "member123",
  "member_is_managed_by_user": false,
  "metadata": "some metadata",
  "minimum_balance": 100,
  "minimum_payment": 10,
  "name": "Test account 2",
  "nickname": "My Checking",
  "original_balance": 10,
  "pay_out_amount": 10,
  "payment_due_at": "10/13/2015 17:57:37",
  "payoff_balance": 10,
  "premium_amount": 1,
  "property_type": "VEHICLE",
  "routing_number": "68899990000000",
  "started_on": "10/13/2025 17:57:37",
  "statement_balance": 1000.5,
  "subtype": "MONEY_MARKET",
  "today_ugl_amount": 1000.5,
  "today_ugl_percentage": 6.9,
  "total_account_value": 1,
  "total_account_value_ugl": 1,
  "type": "CHECKING",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "user_id": "u-1234",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

