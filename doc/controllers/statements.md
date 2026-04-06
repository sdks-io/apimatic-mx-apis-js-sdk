# Statements

With Statements, you can retrieve a user's monthly account statements in PDF format. This data can be used for solutions like personal financial management or risk analysis.

```ts
const statementsApi = new StatementsApi(client);
```

## Class Name

`StatementsApi`

## Methods

* [Fetch Statements](../../doc/controllers/statements.md#fetch-statements)
* [List Statements by Member](../../doc/controllers/statements.md#list-statements-by-member)
* [Read Statement by Member](../../doc/controllers/statements.md#read-statement-by-member)
* [Download Statement PDF](../../doc/controllers/statements.md#download-statement-pdf)


# Fetch Statements

Use this endpoint to fetch the statements associated with a particular member.

```ts
async fetchStatements(
  acceptVersion: string,
  memberIdentifier: string,
  userIdentifier: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MemberResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const memberIdentifier = 'member_identifier8';

const userIdentifier = 'user_identifier6';

try {
  const response = await statementsApi.fetchStatements(
    acceptVersion,
    memberIdentifier,
    userIdentifier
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


# List Statements by Member

Use this endpoint to get an array of available statements.

```ts
async listStatementsByMember(
  acceptVersion: string,
  memberGuid: string,
  userGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<StatementsResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`StatementsResponseBody`](../../doc/models/statements-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await statementsApi.listStatementsByMember(
    acceptVersion,
    memberGuid,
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


# Read Statement by Member

Use this endpoint to read a JSON representation of the statement.

```ts
async readStatementByMember(
  acceptVersion: string,
  memberGuid: string,
  statementGuid: string,
  userGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<StatementResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `statementGuid` | `string` | Template, Required | The unique id for a `statement`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`StatementResponseBody`](../../doc/models/statement-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const statementGuid = 'STA-737a344b-caae-0f6e-1384-01f52e75dcb1';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

try {
  const response = await statementsApi.readStatementByMember(
    acceptVersion,
    memberGuid,
    statementGuid,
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


# Download Statement PDF

Use this endpoint to download a specified statement PDF.

```ts
async downloadStatementPdf(
  acceptVersion: string,
  memberGuid: string,
  statementGuid: string,
  userGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `statementGuid` | `string` | Template, Required | The unique id for a `statement`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const acceptVersion = 'v20250224';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const statementGuid = 'STA-737a344b-caae-0f6e-1384-01f52e75dcb1';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

try {
  const response = await statementsApi.downloadStatementPdf(
    acceptVersion,
    memberGuid,
    statementGuid,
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

