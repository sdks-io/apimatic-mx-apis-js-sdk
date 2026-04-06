# Transactionrules

```ts
const transactionrulesApi = new TransactionrulesApi(client);
```

## Class Name

`TransactionrulesApi`

## Methods

* [List Transaction Rules](../../doc/controllers/transactionrules.md#list-transaction-rules)
* [Create Transaction Rule](../../doc/controllers/transactionrules.md#create-transaction-rule)
* [Read Transaction Rule](../../doc/controllers/transactionrules.md#read-transaction-rule)
* [Update Transaction Rule](../../doc/controllers/transactionrules.md#update-transaction-rule)


# List Transaction Rules

Use this endpoint to read the attributes of all existing transaction rules belonging to the user.

```ts
async listTransactionRules(
  acceptVersion: string,
  userGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransactionRulesResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransactionRulesResponseBody`](../../doc/models/transaction-rules-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await transactionRulesApi.listTransactionRules(
    acceptVersion,
    userGuid,
    page,
    recordsPerPage
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Create Transaction Rule

Use this endpoint to create a new transaction rule. The newly-created `transaction_rule` object will be returned if successful.

For more information about transaction rules, see the [Transaction Rules Guide](/products/experience/pfm/integration-guides/personalization/transaction-rules).

```ts
async createTransactionRule(
  acceptVersion: string,
  userGuid: string,
  body: TransactionRuleCreateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransactionRuleResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TransactionRuleCreateRequestBody`](../../doc/models/transaction-rule-create-request-body.md) | Body, Required | TransactionRule object to be created with optional parameters (description) and required parameters (category_guid and match_description) |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransactionRuleResponseBody`](../../doc/models/transaction-rule-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const body: TransactionRuleCreateRequestBody = {
};

try {
  const response = await transactionRulesApi.createTransactionRule(
    acceptVersion,
    userGuid,
    body
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Read Transaction Rule

Use this endpoint to read the attributes of an existing transaction rule based on the rule’s unique GUID.

```ts
async readTransactionRule(
  acceptVersion: string,
  transactionRuleGuid: string,
  userGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransactionRuleResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `transactionRuleGuid` | `string` | Template, Required | The unique id for a `transaction_rule`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransactionRuleResponseBody`](../../doc/models/transaction-rule-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const transactionRuleGuid = 'TXR-a080e0f9-a2d4-4d6f-9e03-672cc357a4d3';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

try {
  const response = await transactionRulesApi.readTransactionRule(
    acceptVersion,
    transactionRuleGuid,
    userGuid
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Update Transaction Rule

Use this endpoint to update the attributes of a specific transaction rule based on its unique GUID. The API will respond with the updated transaction_rule object. Any attributes not provided will be left unchanged.

For more information about transaction rules, see the [Transaction Rules Guide](/products/experience/pfm/integration-guides/personalization/transaction-rules).

```ts
async updateTransactionRule(
  acceptVersion: string,
  transactionRuleGuid: string,
  userGuid: string,
  body: TransactionRuleUpdateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransactionRuleResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `transactionRuleGuid` | `string` | Template, Required | The unique id for a `transaction_rule`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TransactionRuleUpdateRequestBody`](../../doc/models/transaction-rule-update-request-body.md) | Body, Required | TransactionRule object to be updated |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransactionRuleResponseBody`](../../doc/models/transaction-rule-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const transactionRuleGuid = 'TXR-a080e0f9-a2d4-4d6f-9e03-672cc357a4d3';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const body: TransactionRuleUpdateRequestBody = {
};

try {
  const response = await transactionRulesApi.updateTransactionRule(
    acceptVersion,
    transactionRuleGuid,
    userGuid,
    body
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```

