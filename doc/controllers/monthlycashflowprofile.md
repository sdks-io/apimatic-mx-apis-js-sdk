# Monthlycashflowprofile

```ts
const monthlycashflowprofileApi = new MonthlycashflowprofileApi(client);
```

## Class Name

`MonthlycashflowprofileApi`

## Methods

* [Read Monthly Cash Flow Profile](../../doc/controllers/monthlycashflowprofile.md#read-monthly-cash-flow-profile)
* [Update Monthly Cash Flow Profile](../../doc/controllers/monthlycashflowprofile.md#update-monthly-cash-flow-profile)


# Read Monthly Cash Flow Profile

Read monthly cash flow profile.

```ts
async readMonthlyCashFlowProfile(
  userIdentifier: string,
  acceptVersion: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MonthlyCashFlowResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MonthlyCashFlowResponseBody`](../../doc/models/monthly-cash-flow-response-body.md).

## Example Usage

```ts
const userIdentifier = 'user_identifier6';

const acceptVersion = 'v20250224';

try {
  const response = await monthlyCashFlowProfileApi.readMonthlyCashFlowProfile(
    userIdentifier,
    acceptVersion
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


# Update Monthly Cash Flow Profile

Use this endpoint to update the attributes of a `monthly_cash_flow_profile`.

```ts
async updateMonthlyCashFlowProfile(
  userIdentifier: string,
  acceptVersion: string,
  body: MonthlyCashFlowProfileRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MonthlyCashFlowResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`MonthlyCashFlowProfileRequestBody`](../../doc/models/monthly-cash-flow-profile-request-body.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MonthlyCashFlowResponseBody`](../../doc/models/monthly-cash-flow-response-body.md).

## Example Usage

```ts
const userIdentifier = 'user_identifier6';

const acceptVersion = 'v20250224';

const body: MonthlyCashFlowProfileRequestBody = {
};

try {
  const response = await monthlyCashFlowProfileApi.updateMonthlyCashFlowProfile(
    userIdentifier,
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

