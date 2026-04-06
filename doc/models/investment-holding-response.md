
# Investment Holding Response

*This model accepts additional fields of type unknown.*

## Structure

`InvestmentHoldingResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountGuid` | `string \| undefined` | Optional | The unique identifier for an account. Defined by MX. |
| `costBasis` | `number \| null \| undefined` | Optional | The original value of an asset for tax purposes, usually the purchase price, used to calculate capital gains or losses. Accumulated price. |
| `couponYield` | `string \| null \| undefined` | Optional | The rate of return the bonds coupon rate generates. |
| `currencyCode` | `string \| null \| undefined` | Optional | The three-character ISO 4217 currency code, for example, `USD`. |
| `currentPrice` | `number \| null \| undefined` | Optional | The present market price of a single unit of the holding (for example, stock price per share). |
| `dailyChange` | `number \| null \| undefined` | Optional | The daily change in the `current_price` of the holding since the previous trading day. |
| `description` | `string \| null \| undefined` | Optional | A brief description of the holding, such as the company name for stocks or the bond type for bonds. |
| `expiration` | `string \| null \| undefined` | Optional | The expiration date associated with the holding. |
| `faceValue` | `number \| null \| undefined` | Optional | The nominal value of a bond or fixed-income security, paid to the holder at maturity. |
| `frequency` | `string \| null \| undefined` | Optional | The frequency of the interest paid on the bond (i.e. Annually, Monthly, etc.) |
| `guid` | `string \| null \| undefined` | Optional | The unique identifier for the holding. Defined by MX. |
| `marketValue` | `number \| null \| undefined` | Optional | The current market value of the holding, calculated as the current price times the number of units (shares) owned. |
| `maturityDate` | `string \| null \| undefined` | Optional | The maturity date associated with the holding. |
| `percentageChange` | `number \| null \| undefined` | Optional | The percent change in the `current_price` of the holding compared to a previous time period. It is the percentage change that reflects the `daily_change`. |
| `purchasePrice` | `number \| null \| undefined` | Optional | The average price paid for the holding. |
| `quantity` | `string \| null \| undefined` | Optional | The number of units of the holding owned (for example, number of shares of stock). |
| `rate` | `number \| null \| undefined` | Optional | The interest on the bond, subject to determining the payout amount of the bond. |
| `strikePrice` | `number \| null \| undefined` | Optional | The strike price associated to the option. |
| `symbol` | `string \| null \| undefined` | Optional | The ticker symbol or unique identifier of the holding, used in stock exchanges. |
| `term` | `string \| null \| undefined` | Optional | The length of time until the bond's principal amount is due to be repaid. It is the period from when the bond is issued until it reaches its maturity date. |
| `todayUglAmount` | `number \| null \| undefined` | Optional | The unrealized gain/loss amount for today. |
| `todayUglPercentage` | `number \| null \| undefined` | Optional | The unrealized gain/loss percentage for today. |
| `totalUglAmount` | `number \| null \| undefined` | Optional | The total unrealized gain/loss amount for an investment. |
| `totalUglPercentage` | `number \| null \| undefined` | Optional | The total unrealized gain/loss for the holding since it was acquired. |
| `unvestedQuantity` | `number \| null \| undefined` | Optional | The number of units (for example, shares) of the holding that are not yet vested or owned outright by the holder. |
| `unvestedValue` | `number \| null \| undefined` | Optional | The value of the portion of the holding that is unvested. |
| `userGuid` | `string \| null \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `vestedQuantity` | `number \| null \| undefined` | Optional | The number of units (for example, shares) of the holding that are vested and fully owned by the holder. |
| `vestedValue` | `number \| null \| undefined` | Optional | The value of the portion of the holding that is vested and fully owned by the holder. |
| `createdAt` | `string \| null \| undefined` | Optional | The date and time the investment holding was created, represented in ISO 8601 format with a timestamp. |
| `currentPriceAsOf` | `string \| null \| undefined` | Optional | The date and time when the current price was last updated, represented in ISO 8601 format with a timestamp. |
| `issueDate` | `string \| null \| undefined` | Optional | The date on which a security was issued or made available for sale. |
| `vestingStartDate` | `string \| null \| undefined` | Optional | The date from which the vesting schedule for a holding begins. |
| `vestingEndDate` | `string \| null \| undefined` | Optional | The date from which the vesting schedule for a holding ends. |
| `putOrCall` | `string \| null \| undefined` | Optional | States whether the option is a `PUT` or `CALL`. |
| `holdingType` | `string \| null \| undefined` | Optional | The type of investment (e.g., equity, fixed income, mutual fund, etc.) |
| `termUnit` | `string \| null \| undefined` | Optional | The unit type of the term associated to the bond. (Year, Month, etc.) |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "cost_basis": 827.0,
  "currency_code": "USD",
  "current_price": 15.0,
  "daily_change": 2.5,
  "description": "Guggenheim Defensive Equity ETF",
  "face_value": 1000,
  "frequency": "ANNUALLY",
  "guid": "HOL-d65683e8-9eab-26bb-bcfd-ced159c9abe2",
  "market_value": 989.5,
  "percentage_change": 0.2,
  "purchase_price": 26.3,
  "quantity": "5000.0",
  "symbol": "DEF",
  "today_ugl_amount": 200,
  "today_ugl_percentage": 0.27,
  "total_ugl_amount": 20000,
  "total_ugl_percentage": 26.67,
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "created_at": "02/13/2025 18:08:00",
  "current_price_as_of": "11/06/2023 00:00:00",
  "issue_date": "2015-08-15",
  "holding_type": "MUTUAL_FUND",
  "coupon_yield": "coupon_yield2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

