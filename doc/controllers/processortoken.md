# Processortoken

```ts
const processortokenApi = new ProcessortokenApi(client);
```

## Class Name

`ProcessortokenApi`

## Methods

* [Request Authorization Code](../../doc/controllers/processortoken.md#request-authorization-code)
* [List Tokens](../../doc/controllers/processortoken.md#list-tokens)
* [Request Account Number](../../doc/controllers/processortoken.md#request-account-number)
* [Check Real Time Account Balance](../../doc/controllers/processortoken.md#check-real-time-account-balance)
* [Read Account Balance](../../doc/controllers/processortoken.md#read-account-balance)
* [Get Account Owner Info](../../doc/controllers/processortoken.md#get-account-owner-info)


# Request Authorization Code

Clients use this endpoint to request an authorization code according to the parameters specified in the scope. Clients then pass this code to processors. Processor access is scoped only to the GUIDs and features specified in this request. Before requesting an authorization code which includes a member in the scope, clients must have verified that member.

```ts
async requestAuthorizationCode(
  acceptVersion: string,
  body: AuthorizationCodeRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AuthorizationCodeResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`AuthorizationCodeRequestBody`](../../doc/models/authorization-code-request-body.md) | Body, Required | The scope for the authorization code. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AuthorizationCodeResponseBody`](../../doc/models/authorization-code-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const body: AuthorizationCodeRequestBody = {
};

try {
  const response = await processorTokenApi.requestAuthorizationCode(
    acceptVersion,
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


# List Tokens

View a list of tokens that exist for a user, member, or account.

```ts
async listTokens(
  acceptVersion: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TokenResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TokenResponseBody`](../../doc/models/token-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

try {
  const response = await processorTokenApi.listTokens(acceptVersion);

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


# Request Account Number

Get account information such as routing number and account number, scoped to your access token.

```ts
async requestAccountNumber(
  acceptVersion: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ProcessorAccountNumberBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ProcessorAccountNumberBody`](../../doc/models/processor-account-number-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

try {
  const response = await processorTokenApi.requestAccountNumber(acceptVersion);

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


# Check Real Time Account Balance

Check the real-time account balance using your access token.

```ts
async checkRealTimeAccountBalance(
  acceptVersion: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MemberResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

try {
  const response = await processorTokenApi.checkRealTimeAccountBalance(acceptVersion);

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


# Read Account Balance

Read the account balance (Processors Only)

```ts
async readAccountBalance(
  acceptVersion: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentAccountBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentAccountBody`](../../doc/models/payment-account-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

try {
  const response = await processorTokenApi.readAccountBalance(acceptVersion);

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


# Get Account Owner Info

Get account owner information (Processors Only)

```ts
async getAccountOwnerInfo(
  acceptVersion: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ProcessorOwnerBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ProcessorOwnerBody`](../../doc/models/processor-owner-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

try {
  const response = await processorTokenApi.getAccountOwnerInfo(acceptVersion);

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

