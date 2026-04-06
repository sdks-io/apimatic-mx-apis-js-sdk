# Verifiablecredentials

```ts
const verifiablecredentialsApi = new VerifiablecredentialsApi(client);
```

## Class Name

`VerifiablecredentialsApi`

## Methods

* [Get Identity Data](../../doc/controllers/verifiablecredentials.md#get-identity-data)
* [Get Accounts Data](../../doc/controllers/verifiablecredentials.md#get-accounts-data)
* [Get Transactions Data](../../doc/controllers/verifiablecredentials.md#get-transactions-data)


# Get Identity Data

Get an MX-issued verifiable credential of a user's identity data.

```ts
async getIdentityData(
  acceptVersion: string,
  userGuid: string,
  memberGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<VcResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`VcResponse`](../../doc/models/vc-response.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

try {
  const response = await verifiableCredentialsApi.getIdentityData(
    acceptVersion,
    userGuid,
    memberGuid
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


# Get Accounts Data

Get an MX-issued verifiable credential of a user's accounts data.

```ts
async getAccountsData(
  acceptVersion: string,
  userGuid: string,
  memberGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<VcResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`VcResponse`](../../doc/models/vc-response.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

try {
  const response = await verifiableCredentialsApi.getAccountsData(
    acceptVersion,
    userGuid,
    memberGuid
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


# Get Transactions Data

Get an MX-issued verifiable credential of a user's transaction data.

```ts
async getTransactionsData(
  acceptVersion: string,
  userGuid: string,
  accountGuid: string,
  startTime?: string,
  endTime?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<VcResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `startTime` | `string \| undefined` | Query, Optional | Filter transactions from this date. Must be in the format YYYY-MM-DD. The range is limited to 1 year. |
| `endTime` | `string \| undefined` | Query, Optional | Filter transactions to this date. Must be in the format YYYY-MM-DD. The range is limited to 1 year. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`VcResponse`](../../doc/models/vc-response.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

const startTime = '2015-09-20';

const endTime = '2015-09-20';

try {
  const response = await verifiableCredentialsApi.getTransactionsData(
    acceptVersion,
    userGuid,
    accountGuid,
    startTime,
    endTime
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

