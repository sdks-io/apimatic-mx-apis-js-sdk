# Categories

A `transaction` can have its `category` set to one of MX’s default categories or a custom category for a specific `user`.

See [Default Categories and Subcategories](docs.mx.com/api-reference/platform-api/reference/categories#default-categories-and-subcategories) for a complete list.

```ts
const categoriesApi = new CategoriesApi(client);
```

## Class Name

`CategoriesApi`

## Methods

* [List Default Categories](../../doc/controllers/categories.md#list-default-categories)
* [Read Default Category](../../doc/controllers/categories.md#read-default-category)
* [List Date Range Category Totals by Account](../../doc/controllers/categories.md#list-date-range-category-totals-by-account)
* [List Category Totals by User](../../doc/controllers/categories.md#list-category-totals-by-user)
* [List Categories](../../doc/controllers/categories.md#list-categories)
* [Create Category](../../doc/controllers/categories.md#create-category)
* [List Default Categories by User](../../doc/controllers/categories.md#list-default-categories-by-user)
* [Delete Category](../../doc/controllers/categories.md#delete-category)
* [Read Category](../../doc/controllers/categories.md#read-category)
* [Update Category](../../doc/controllers/categories.md#update-category)


# List Default Categories

Use this endpoint to retrieve a list of all the default categories and subcategories offered within the MX Platform API. In other words, each item in the returned list will have its `is_default` field set to `true`. There are currently 119 default categories and subcategories. Both the _list default categories_ and _list default categories by user_ endpoints return the same results. The different routes are provided for convenience.

```ts
async listDefaultCategories(
  acceptVersion: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CategoriesResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CategoriesResponseBody`](../../doc/models/categories-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await categoriesApi.listDefaultCategories(
    acceptVersion,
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


# Read Default Category

Use this endpoint to read the attributes of a default category.

```ts
async readDefaultCategory(
  acceptVersion: string,
  categoryGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CategoryResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `categoryGuid` | `string` | Template, Required | The unique id for a `category`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CategoryResponseBody`](../../doc/models/category-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const categoryGuid = 'CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874';

try {
  const response = await categoriesApi.readDefaultCategory(
    acceptVersion,
    categoryGuid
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


# List Date Range Category Totals by Account

Returns a list of categories that have transactions dated within the provided date range, and the total of all transactions that belong to each category.

```ts
async listDateRangeCategoryTotalsByAccount(
  acceptVersion: string,
  userGuid: string,
  accountGuid: string,
  fromDate: string,
  toDate: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<DateRangeCategoryTotalsResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `fromDate` | `string` | Query, Required | Filter transactions from this date. This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 120 days ago if not provided. |
| `toDate` | `string` | Query, Required | Filter transactions to this date (at midnight). This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`DateRangeCategoryTotalsResponseBody`](../../doc/models/date-range-category-totals-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

const fromDate = '2024-02-01';

const toDate = '2024-08-28';

try {
  const response = await categoriesApi.listDateRangeCategoryTotalsByAccount(
    acceptVersion,
    userGuid,
    accountGuid,
    fromDate,
    toDate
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


# List Category Totals by User

Returns a list of categories that have transactions dated within the provided date range, and the total of all transactions that belong to each category.

```ts
async listCategoryTotalsByUser(
  acceptVersion: string,
  userGuid: string,
  fromDate: string,
  toDate: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<DateRangeCategoryTotalsResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `fromDate` | `string` | Query, Required | Filter transactions from this date. This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 120 days ago if not provided. |
| `toDate` | `string` | Query, Required | Filter transactions to this date (at midnight). This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`DateRangeCategoryTotalsResponseBody`](../../doc/models/date-range-category-totals-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const fromDate = '2024-02-01';

const toDate = '2024-08-28';

try {
  const response = await categoriesApi.listCategoryTotalsByUser(
    acceptVersion,
    userGuid,
    fromDate,
    toDate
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


# List Categories

Use this endpoint to list all categories associated with a `user`, including both default and custom categories.

```ts
async listCategories(
  acceptVersion: string,
  userGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CategoriesResponseBody>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CategoriesResponseBody`](../../doc/models/categories-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await categoriesApi.listCategories(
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


# Create Category

Use this endpoint to create a new custom category for a specific `user`.

```ts
async createCategory(
  acceptVersion: string,
  userGuid: string,
  body: CategoryCreateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CategoryResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`CategoryCreateRequestBody`](../../doc/models/category-create-request-body.md) | Body, Required | Custom category object to be created |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CategoryResponseBody`](../../doc/models/category-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const body: CategoryCreateRequestBody = {
};

try {
  const response = await categoriesApi.createCategory(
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


# List Default Categories by User

Use this endpoint to retrieve a list of all the default categories and subcategories, scoped by user, offered within the MX Platform API. In other words, each item in the returned list will have its `is_default` field set to `true`. There are currently 119 default categories and subcategories. Both the _list default categories_ and _list default categories by user_ endpoints return the same results. The different routes are provided for convenience.

```ts
async listDefaultCategoriesByUser(
  acceptVersion: string,
  userGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CategoriesResponseBody>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CategoriesResponseBody`](../../doc/models/categories-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await categoriesApi.listDefaultCategoriesByUser(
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


# Delete Category

Use this endpoint to delete a specific custom category according to its unique GUID. The API will respond with an empty object and a status of `204 No Content`.

```ts
async deleteCategory(
  acceptVersion: string,
  categoryGuid: string,
  userGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `categoryGuid` | `string` | Template, Required | The unique id for a `category`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const acceptVersion = 'v20250224';

const categoryGuid = 'CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

try {
  const response = await categoriesApi.deleteCategory(
    acceptVersion,
    categoryGuid,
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


# Read Category

Use this endpoint to read the attributes of either a default category or a custom category.

```ts
async readCategory(
  acceptVersion: string,
  categoryGuid: string,
  userGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CategoryResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `categoryGuid` | `string` | Template, Required | The unique id for a `category`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CategoryResponseBody`](../../doc/models/category-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const categoryGuid = 'CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

try {
  const response = await categoriesApi.readCategory(
    acceptVersion,
    categoryGuid,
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


# Update Category

Use this endpoint to update the attributes of a custom category according to its unique GUID.

```ts
async updateCategory(
  acceptVersion: string,
  categoryGuid: string,
  userGuid: string,
  body: CategoryUpdateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CategoryResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `categoryGuid` | `string` | Template, Required | The unique id for a `category`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`CategoryUpdateRequestBody`](../../doc/models/category-update-request-body.md) | Body, Required | Category object to be updated (While no single parameter is required, the `category` object cannot be empty) |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CategoryResponseBody`](../../doc/models/category-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const categoryGuid = 'CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const body: CategoryUpdateRequestBody = {
};

try {
  const response = await categoriesApi.updateCategory(
    acceptVersion,
    categoryGuid,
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

