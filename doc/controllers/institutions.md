# Institutions

Institutions represent a financial institution.

A single real-world financial institution may have several `institution` objects on the MX platform.

For example, the mortgage division of a financial institution might use a separate system than its everyday banking division, which is different from its credit card division.

For more info, see [Institutions Overview](docs.mx.com/api-reference/reference/institutions).

```ts
const institutionsApi = new InstitutionsApi(client);
```

## Class Name

`InstitutionsApi`

## Methods

* [List Institutions](../../doc/controllers/institutions.md#list-institutions)
* [List Favorite Institutions](../../doc/controllers/institutions.md#list-favorite-institutions)
* [Read Institution](../../doc/controllers/institutions.md#read-institution)
* [List Institution Credentials](../../doc/controllers/institutions.md#list-institution-credentials)


# List Institutions

Lists financial institutions available through the MX platform. This endpoint has been updated in `v20250224` to enhance search and filtering capabilities based on the products supported by each institution.

```ts
async listInstitutions(
  acceptVersion: string,
  name?: string,
  isoCountryCode?: string[],
  page?: number,
  recordsPerPage?: number,
  supportedProducts?: SupportedProduct1[],
  requestOptions?: RequestOptions
): Promise<ApiResponse<InstitutionsResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `name` | `string \| undefined` | Query, Optional | This will list only institutions in which the appended string appears. |
| `isoCountryCode` | `string[] \| undefined` | Query, Optional | An array of strings that filters institutions in the widget by the specified country code. Acceptable codes include `US`, `CA`, and `MX` (Mexico). |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `supportedProducts` | [`SupportedProduct1[] \| undefined`](../../doc/models/supported-product-1.md) | Query, Optional | Filters institutions that support specific products. Values may include account_verification, identity_verification, transactions, transaction_history, statements, investments.<br><br>For example, institutions that support account_verification and statements, `?supported_products[]=account_verification&supported_products[]=statements`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`InstitutionsResponseBody`](../../doc/models/institutions-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const name = 'mxbank';

const isoCountryCode: string[] = [
  'US',
  'CA'
];

const page = 1;

const recordsPerPage = 10;

const supportedProducts: SupportedProduct1[] = [
  SupportedProduct1.AccountVerification,
  SupportedProduct1.Statements
];

try {
  const response = await institutionsApi.listInstitutions(
    acceptVersion,
    name,
    isoCountryCode,
    page,
    recordsPerPage,
    supportedProducts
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


# List Favorite Institutions

This endpoint returns a paginated list containing institutions that have been set as favorites, sorted by popularity. Please contact MX to set a list of favorites.

```ts
async listFavoriteInstitutions(
  isoCountryCode?: string[],
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<InstitutionsResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `isoCountryCode` | `string[] \| undefined` | Query, Optional | An array of strings that filters institutions in the widget by the specified country code. Acceptable codes include `US`, `CA`, and `MX` (Mexico). |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`InstitutionsResponseBody`](../../doc/models/institutions-response-body.md).

## Example Usage

```ts
const isoCountryCode: string[] = [
  'US',
  'CA'
];

const page = 1;

const recordsPerPage = 10;

try {
  const response = await institutionsApi.listFavoriteInstitutions(
    isoCountryCode,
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


# Read Institution

This endpoint returns information about the institution specified by `institution_code`. The `v20250224` update enhances the granularity of the information provided about the services and products supported by the institution.

```ts
async readInstitution(
  acceptVersion: string,
  institutionCode: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<InstitutionResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `institutionCode` | `string` | Template, Required | A unique identifier for each institution, defined by MX. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`InstitutionResponseBody`](../../doc/models/institution-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const institutionCode = 'mxbank';

try {
  const response = await institutionsApi.readInstitution(
    acceptVersion,
    institutionCode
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


# List Institution Credentials

Use this endpoint to see which credentials will be needed to create a member for a specific institution.

Passing an invalid `institution_identifier` returns a `404`.

```ts
async listInstitutionCredentials(
  acceptVersion: string,
  institutionIdentifier: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CredentialsResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `institutionIdentifier` | `string` | Template, Required | The identifier for the institution. For this identifier, use either the `institution_code` or the institution `guid`. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CredentialsResponseBody`](../../doc/models/credentials-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const institutionIdentifier = 'mxbank';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await institutionsApi.listInstitutionCredentials(
    acceptVersion,
    institutionIdentifier,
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

