# Achreturn

```ts
const achreturnApi = new AchreturnApi(client);
```

## Class Name

`AchreturnApi`

## Methods

* [Read ACH Retrun](../../doc/controllers/achreturn.md#read-ach-retrun)
* [List ACH Retruns](../../doc/controllers/achreturn.md#list-ach-retruns)
* [Create ACH Return](../../doc/controllers/achreturn.md#create-ach-return)


# Read ACH Retrun

:::warning
The features documented here are in a beta state, and this documentation is considered draft material subject to frequent change.
:::
Use this endpoint to get an ACH return by its `guid` or `id`.

```ts
async readAchRetrun(
  achReturnGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AchReturnResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `achReturnGuid` | `string` | Template, Required | The unique identifier (`guid`) for the ACH return. Defined by MX. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AchReturnResponseBody`](../../doc/models/ach-return-response-body.md).

## Example Usage

```ts
const achReturnGuid = 'ach_return_guid2';

try {
  const response = await achReturnApi.readAchRetrun(achReturnGuid);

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


# List ACH Retruns

:::warning
The features documented here are in a beta state, and this documentation is considered draft material subject to frequent change.
:::
Use this endpoint to get all ACH returns.

```ts
async listAchRetruns(
  institutionGuid?: string,
  returnedAt?: string,
  resolvedStatusAt?: string,
  returnCode?: string,
  returnStatus?: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AchReturnsResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `institutionGuid` | `string \| undefined` | Query, Optional | The identifier for the institution associated with the ACH return. Defined by MX. |
| `returnedAt` | `string \| undefined` | Query, Optional | The date and time when the return was reported by the Receiving Financial Depository Institution (RDFI) in ISO 8601 format without timestamp. |
| `resolvedStatusAt` | `string \| undefined` | Query, Optional | The date and time when the return was resolved by the Receiving Financial Depository Institution (RDFI) in ISO 8601 format without timestamp |
| `returnCode` | `string \| undefined` | Query, Optional | The associated ACH return code and notice of change code. See [Return Codes](/api-reference/platform-api/reference/ach-return-fields/#return-codes) for a complete list. |
| `returnStatus` | `string \| undefined` | Query, Optional | The status of the return. See [Return Statuses](/api-reference/platform-api/reference/ach-return-fields/#return-status) for a complete list. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AchReturnsResponseBody`](../../doc/models/ach-returns-response-body.md).

## Example Usage

```ts
const returnedAt = '02/13/2025 18:09:00';

const resolvedStatusAt = '02/13/2025 18:09:00';

const returnStatus = 'SUBMITTED';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await achReturnApi.listAchRetruns(
    undefined,
    returnedAt,
    resolvedStatusAt,
    undefined,
    returnStatus,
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


# Create ACH Return

:::warning
The features documented here are in a beta state, and this documentation is considered draft material subject to frequent change.
:::

Use this endpoint to create an ACH return in our system.

```ts
async createAchReturn(
  body: AchReturnCreateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AchReturnResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AchReturnCreateRequestBody`](../../doc/models/ach-return-create-request-body.md) | Body, Required | ACH return object to be created. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AchReturnResponseBody`](../../doc/models/ach-return-response-body.md).

## Example Usage

```ts
const body: AchReturnCreateRequestBody = {
};

try {
  const response = await achReturnApi.createAchReturn(body);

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

