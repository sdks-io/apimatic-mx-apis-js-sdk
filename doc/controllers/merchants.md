# Merchants

Merchants are representations of a transaction’s origin. For example, if you buy a coffee at Starbucks, the transaction merchant will be `Starbucks`.

Use the `merchant_guid` and a `merchant_location_guidon` any `transaction` object to access Merchant endpoints for details like the merchant’s name, logo URL, website, street address, and more.

```ts
const merchantsApi = new MerchantsApi(client);
```

## Class Name

`MerchantsApi`

## Methods

* [Read Merchant Location](../../doc/controllers/merchants.md#read-merchant-location)
* [List Merchants](../../doc/controllers/merchants.md#list-merchants)
* [Read Merchant](../../doc/controllers/merchants.md#read-merchant)


# Read Merchant Location

This endpoint returns the specified `merchant_location` resource. The `merchant_location_guid` can be found on `transaction` objects.

```ts
async readMerchantLocation(
  acceptVersion: string,
  merchantLocationGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MerchantLocationResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `merchantLocationGuid` | `string` | Template, Required | The unique id for a `merchant_location`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MerchantLocationResponseBody`](../../doc/models/merchant-location-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const merchantLocationGuid = 'MCH-09466f0a-fb58-9d1a-bae2-2af0afbea621';

try {
  const response = await merchantsApi.readMerchantLocation(
    acceptVersion,
    merchantLocationGuid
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


# List Merchants

This endpoint returns a paginated list of all the merchants in the MX system.

```ts
async listMerchants(
  acceptVersion: string,
  name?: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MerchantsResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `name` | `string \| undefined` | Query, Optional | This will list only merchants in which the appended string appears. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MerchantsResponseBody`](../../doc/models/merchants-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const name = 'Comcast';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await merchantsApi.listMerchants(
    acceptVersion,
    name,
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


# Read Merchant

Returns information about a particular merchant, such as a logo, name, and website.

```ts
async readMerchant(
  acceptVersion: string,
  merchantGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MerchantResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `merchantGuid` | `string` | Template, Required | The unique id for a `merchant`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MerchantResponseBody`](../../doc/models/merchant-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const merchantGuid = 'MCH-7ed79542-884d-2b1b-dd74-501c5cc9d25b';

try {
  const response = await merchantsApi.readMerchant(
    acceptVersion,
    merchantGuid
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

