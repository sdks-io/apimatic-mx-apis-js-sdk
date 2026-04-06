# Spendingplan

```ts
const spendingplanApi = new SpendingplanApi(client);
```

## Class Name

`SpendingplanApi`

## Methods

* [Create Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#create-spending-plan-iteration-item)
* [List Spending Plan Iteration Items](../../doc/controllers/spendingplan.md#list-spending-plan-iteration-items)
* [Create Spending Plan](../../doc/controllers/spendingplan.md#create-spending-plan)
* [List Spending Plans](../../doc/controllers/spendingplan.md#list-spending-plans)
* [Delete Spending Plan Account](../../doc/controllers/spendingplan.md#delete-spending-plan-account)
* [Read Spending Plan Account](../../doc/controllers/spendingplan.md#read-spending-plan-account)
* [Delete Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#delete-spending-plan-iteration-item)
* [Read Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#read-spending-plan-iteration-item)
* [Update Spending Plan Iteration Item](../../doc/controllers/spendingplan.md#update-spending-plan-iteration-item)
* [Delete Spending Plan](../../doc/controllers/spendingplan.md#delete-spending-plan)
* [Read Spending Plan User](../../doc/controllers/spendingplan.md#read-spending-plan-user)
* [List Spending Plan Accounts](../../doc/controllers/spendingplan.md#list-spending-plan-accounts)
* [List Spending Plan Iterations](../../doc/controllers/spendingplan.md#list-spending-plan-iterations)
* [Read Current Spending Plan Iteration](../../doc/controllers/spendingplan.md#read-current-spending-plan-iteration)
* [Read Spending Plan Iteration](../../doc/controllers/spendingplan.md#read-spending-plan-iteration)


# Create Spending Plan Iteration Item

This endpoint creates a new `spending_plan_iteration_item`.

```ts
async createSpendingPlanIterationItem(
  acceptVersion: string,
  spendingPlanGuid: string,
  userGuid: string,
  body: SpendingPlanIterationItemCreateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SpendingPlanIterationItemResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`SpendingPlanIterationItemCreateRequestBody`](../../doc/models/spending-plan-iteration-item-create-request-body.md) | Body, Required | Iteration item to be created with required parameter (planned_amount) |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SpendingPlanIterationItemResponse`](../../doc/models/spending-plan-iteration-item-response.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const body: SpendingPlanIterationItemCreateRequestBody = {
  plannedAmount: 61.11,
  categoryGuid: 'CAT-b6d61a19-30a7-e852-2703-bdfb4072289e',
  itemType: 1,
  scheduledPaymentGuid: 'SCP-c731988a-712f-4f83-9b3b-0aa5b3d5208b',
  topLevelCategoryGuid: 'CAT-9588eaad-90a4-bb5c-66c8-1812503d0db8',
};

try {
  const response = await spendingPlanApi.createSpendingPlanIterationItem(
    acceptVersion,
    spendingPlanGuid,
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


# List Spending Plan Iteration Items

Use this endpoint to list all the spending plan `iteration_items` associated with the `iteration`.

```ts
async listSpendingPlanIterationItems(
  acceptVersion: string,
  userGuid: string,
  spendingPlanGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SpendingPlanIterationItemsResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SpendingPlanIterationItemsResponseBody`](../../doc/models/spending-plan-iteration-items-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await spendingPlanApi.listSpendingPlanIterationItems(
    acceptVersion,
    userGuid,
    spendingPlanGuid,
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


# Create Spending Plan

This endpoint creates a new `spending_plan` for the user.

```ts
async createSpendingPlan(
  acceptVersion: string,
  userGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SpendingPlanResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SpendingPlanResponse`](../../doc/models/spending-plan-response.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

try {
  const response = await spendingPlanApi.createSpendingPlan(
    acceptVersion,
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


# List Spending Plans

Use this endpoint to list all the spending plans associated with the user.

```ts
async listSpendingPlans(
  acceptVersion: string,
  userGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SpendingPlansResponseBody>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SpendingPlansResponseBody`](../../doc/models/spending-plans-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await spendingPlanApi.listSpendingPlans(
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


# Delete Spending Plan Account

Use this endpoint to delete a `spending_plan_account`.

```ts
async deleteSpendingPlanAccount(
  acceptVersion: string,
  userGuid: string,
  spendingPlanGuid: string,
  spendingPlanAccountGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `spendingPlanAccountGuid` | `string` | Template, Required | The unique ID for the specified account. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

const spendingPlanAccountGuid = 'ACT-e9f80fee-84da-7s7r-9a5e-0346g4279b4c';

try {
  const response = await spendingPlanApi.deleteSpendingPlanAccount(
    acceptVersion,
    userGuid,
    spendingPlanGuid,
    spendingPlanAccountGuid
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


# Read Spending Plan Account

Use this endpoint to read the attributes of a specific spending plan account according to its unique GUID.

```ts
async readSpendingPlanAccount(
  acceptVersion: string,
  userGuid: string,
  spendingPlanGuid: string,
  spendingPlanAccountGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SpendingPlanAccountResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `spendingPlanAccountGuid` | `string` | Template, Required | The unique ID for the specified account. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SpendingPlanAccountResponse`](../../doc/models/spending-plan-account-response.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

const spendingPlanAccountGuid = 'ACT-e9f80fee-84da-7s7r-9a5e-0346g4279b4c';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await spendingPlanApi.readSpendingPlanAccount(
    acceptVersion,
    userGuid,
    spendingPlanGuid,
    spendingPlanAccountGuid,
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


# Delete Spending Plan Iteration Item

Use this endpoint to delete a spending plan `iteration_item`.

```ts
async deleteSpendingPlanIterationItem(
  acceptVersion: string,
  userGuid: string,
  spendingPlanGuid: string,
  iterationItemGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationItemGuid` | `string` | Template, Required | The unique ID for the `iteration_item`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

const iterationItemGuid = 'SII-a4dc1549-da28-1245-9c9c-53eee4cdfbe3';

try {
  const response = await spendingPlanApi.deleteSpendingPlanIterationItem(
    acceptVersion,
    userGuid,
    spendingPlanGuid,
    iterationItemGuid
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


# Read Spending Plan Iteration Item

Use this endpoint to read the attributes of a specific spending plan `iteration_item` according to its unique GUID.

```ts
async readSpendingPlanIterationItem(
  acceptVersion: string,
  userGuid: string,
  spendingPlanGuid: string,
  iterationItemGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SpendingPlanIterationItemResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationItemGuid` | `string` | Template, Required | The unique ID for the `iteration_item`. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SpendingPlanIterationItemResponse`](../../doc/models/spending-plan-iteration-item-response.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

const iterationItemGuid = 'SII-a4dc1549-da28-1245-9c9c-53eee4cdfbe3';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await spendingPlanApi.readSpendingPlanIterationItem(
    acceptVersion,
    userGuid,
    spendingPlanGuid,
    iterationItemGuid,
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


# Update Spending Plan Iteration Item

Use this endpoint to update an existing `spending_plan_iteration_item`.

```ts
async updateSpendingPlanIterationItem(
  acceptVersion: string,
  userGuid: string,
  spendingPlanGuid: string,
  iterationItemGuid: string,
  body: SpendingPlanIterationItemCreateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SpendingPlanIterationItemResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationItemGuid` | `string` | Template, Required | The unique ID for the `iteration_item`. |
| `body` | [`SpendingPlanIterationItemCreateRequestBody`](../../doc/models/spending-plan-iteration-item-create-request-body.md) | Body, Required | Iteration item to be updated with required parameter (planned_amount) |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SpendingPlanIterationItemResponse`](../../doc/models/spending-plan-iteration-item-response.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

const iterationItemGuid = 'SII-a4dc1549-da28-1245-9c9c-53eee4cdfbe3';

const body: SpendingPlanIterationItemCreateRequestBody = {
  plannedAmount: 61.11,
  categoryGuid: 'CAT-b6d61a19-30a7-e852-2703-bdfb4072289e',
  itemType: 1,
  scheduledPaymentGuid: 'SCP-c731988a-712f-4f83-9b3b-0aa5b3d5208b',
  topLevelCategoryGuid: 'CAT-9588eaad-90a4-bb5c-66c8-1812503d0db8',
};

try {
  const response = await spendingPlanApi.updateSpendingPlanIterationItem(
    acceptVersion,
    userGuid,
    spendingPlanGuid,
    iterationItemGuid,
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


# Delete Spending Plan

Use this endpoint to delete a user's `spending_plan`.

```ts
async deleteSpendingPlan(
  acceptVersion: string,
  userGuid: string,
  spendingPlanGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

try {
  const response = await spendingPlanApi.deleteSpendingPlan(
    acceptVersion,
    userGuid,
    spendingPlanGuid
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


# Read Spending Plan User

Use this endpoint to read the attributes of a specific spending plan according to its unique GUID.

```ts
async readSpendingPlanUser(
  acceptVersion: string,
  userGuid: string,
  spendingPlanGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SpendingPlanResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SpendingPlanResponse`](../../doc/models/spending-plan-response.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await spendingPlanApi.readSpendingPlanUser(
    acceptVersion,
    userGuid,
    spendingPlanGuid,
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


# List Spending Plan Accounts

Use this endpoint to list all the spending plan accounts associated with the spending plan.

```ts
async listSpendingPlanAccounts(
  acceptVersion: string,
  userGuid: string,
  spendingPlanGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SpendingPlanAccountsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SpendingPlanAccountsResponse`](../../doc/models/spending-plan-accounts-response.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await spendingPlanApi.listSpendingPlanAccounts(
    acceptVersion,
    userGuid,
    spendingPlanGuid,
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


# List Spending Plan Iterations

Use this endpoint to list all the spending plan `iterations` associated with the `spending_plan`.

```ts
async listSpendingPlanIterations(
  acceptVersion: string,
  userGuid: string,
  spendingPlanGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SpendingPlanIterationsResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SpendingPlanIterationsResponse`](../../doc/models/spending-plan-iterations-response.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await spendingPlanApi.listSpendingPlanIterations(
    acceptVersion,
    userGuid,
    spendingPlanGuid,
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


# Read Current Spending Plan Iteration

Use this endpoint to read the attributes of the current spending plan `iteration`.

```ts
async readCurrentSpendingPlanIteration(
  acceptVersion: string,
  userGuid: string,
  spendingPlanGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SpendingPlanIterationResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SpendingPlanIterationResponse`](../../doc/models/spending-plan-iteration-response.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await spendingPlanApi.readCurrentSpendingPlanIteration(
    acceptVersion,
    userGuid,
    spendingPlanGuid,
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


# Read Spending Plan Iteration

Use this endpoint to read the attributes of a specific spending plan `iteration` according to its `iteration_number`.

```ts
async readSpendingPlanIteration(
  acceptVersion: string,
  userGuid: string,
  spendingPlanGuid: string,
  iterationNumber: number,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<SpendingPlanIterationResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `spendingPlanGuid` | `string` | Template, Required | The unique ID for the `spending_plan`. |
| `iterationNumber` | `number` | Template, Required | The current iteration number for the spending plan `iteration`. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`SpendingPlanIterationResponse`](../../doc/models/spending-plan-iteration-response.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const spendingPlanGuid = 'SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262';

const iterationNumber = 1;

const page = 1;

const recordsPerPage = 10;

try {
  const response = await spendingPlanApi.readSpendingPlanIteration(
    acceptVersion,
    userGuid,
    spendingPlanGuid,
    iterationNumber,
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

