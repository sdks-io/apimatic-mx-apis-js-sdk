# Manageddata Deprecated

```ts
const manageddataDeprecatedApi = new ManageddataDeprecatedApi(client);
```

## Class Name

`ManageddataDeprecatedApi`

## Methods

* [List Managed Institutions](../../doc/controllers/manageddata-deprecated.md#list-managed-institutions)
* [List Managed Members](../../doc/controllers/manageddata-deprecated.md#list-managed-members)
* [Create Managed Member](../../doc/controllers/manageddata-deprecated.md#create-managed-member)
* [Delete Managed Member](../../doc/controllers/manageddata-deprecated.md#delete-managed-member)
* [Read Managed Member](../../doc/controllers/manageddata-deprecated.md#read-managed-member)
* [Update Managed Member](../../doc/controllers/manageddata-deprecated.md#update-managed-member)
* [List Managed Accounts](../../doc/controllers/manageddata-deprecated.md#list-managed-accounts)
* [Create Managed Account](../../doc/controllers/manageddata-deprecated.md#create-managed-account)
* [Delete Managed Account](../../doc/controllers/manageddata-deprecated.md#delete-managed-account)
* [Read Managed Account](../../doc/controllers/manageddata-deprecated.md#read-managed-account)
* [Update Managed Account](../../doc/controllers/manageddata-deprecated.md#update-managed-account)
* [List Managed Transactions](../../doc/controllers/manageddata-deprecated.md#list-managed-transactions)
* [Create Managed Transaction](../../doc/controllers/manageddata-deprecated.md#create-managed-transaction)
* [Delete Managed Transaction](../../doc/controllers/manageddata-deprecated.md#delete-managed-transaction)
* [Read Managed Transaction](../../doc/controllers/manageddata-deprecated.md#read-managed-transaction)
* [Update Managed Transaction](../../doc/controllers/manageddata-deprecated.md#update-managed-transaction)


# List Managed Institutions

**This endpoint is deprecated.**

This endpoint returns a list of institutions which can be used to create partner-managed members.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration)
:::

```ts
async listManagedInstitutions(
  acceptVersion: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<InstitutionsResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`InstitutionsResponseBody`](../../doc/models/institutions-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await managedDataDeprecatedApi.listManagedInstitutions(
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


# List Managed Members

**This endpoint is deprecated.**

This endpoint returns a list of all the partner-managed members associated with the specified `user`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async listManagedMembers(
  acceptVersion: string,
  userGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MembersResponseBody>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MembersResponseBody`](../../doc/models/members-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await managedDataDeprecatedApi.listManagedMembers(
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


# Create Managed Member

**This endpoint is deprecated.**

Use this endpoint to create a new partner-managed `member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async createManagedMember(
  acceptVersion: string,
  userGuid: string,
  body: ManagedMemberCreateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MemberResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedMemberCreateRequestBody`](../../doc/models/managed-member-create-request-body.md) | Body, Required | Managed member to be created. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const body: ManagedMemberCreateRequestBody = {
};

try {
  const response = await managedDataDeprecatedApi.createManagedMember(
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


# Delete Managed Member

**This endpoint is deprecated.**

Use this endpoint to delete the specified partner-managed `member`. The endpoint will respond with a status of `204 No Content` without a resource.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async deleteManagedMember(
  acceptVersion: string,
  memberGuid: string,
  accept: string,
  userGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `accept` | `string` | Header, Required | Specifies the media type expected in the response. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const acceptVersion = 'v20250224';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const accept = 'application/json';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

try {
  const response = await managedDataDeprecatedApi.deleteManagedMember(
    acceptVersion,
    memberGuid,
    accept,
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


# Read Managed Member

**This endpoint is deprecated.**

This endpoint returns the attributes of the specified partner-managed`member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async readManagedMember(
  acceptVersion: string,
  memberGuid: string,
  userGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MemberResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

try {
  const response = await managedDataDeprecatedApi.readManagedMember(
    acceptVersion,
    memberGuid,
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


# Update Managed Member

**This endpoint is deprecated.**

Use this endpoint to update the attributes of the specified partner_managed `member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async updateManagedMember(
  acceptVersion: string,
  memberGuid: string,
  userGuid: string,
  body: ManagedMemberUpdateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MemberResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedMemberUpdateRequestBody`](../../doc/models/managed-member-update-request-body.md) | Body, Required | Managed member object to be updated (While no single parameter is required, the request body can't be empty).<br><br>:::warning Deprecated<br>This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).<br>::: |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const body: ManagedMemberUpdateRequestBody = {
};

try {
  const response = await managedDataDeprecatedApi.updateManagedMember(
    acceptVersion,
    memberGuid,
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


# List Managed Accounts

**This endpoint is deprecated.**

Use this endpoint to retrieve a list of all the partner-managed accounts associated with the given partner-managed member.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async listManagedAccounts(
  acceptVersion: string,
  memberGuid: string,
  userGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AccountsResponseBody>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AccountsResponseBody`](../../doc/models/accounts-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await managedDataDeprecatedApi.listManagedAccounts(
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


# Create Managed Account

**This endpoint is deprecated.**

Use this endpoint to create a partner-managed account.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async createManagedAccount(
  acceptVersion: string,
  memberGuid: string,
  userGuid: string,
  body: ManagedAccountCreateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AccountResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedAccountCreateRequestBody`](../../doc/models/managed-account-create-request-body.md) | Body, Required | Managed account to be created. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AccountResponseBody`](../../doc/models/account-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const body: ManagedAccountCreateRequestBody = {
};

try {
  const response = await managedDataDeprecatedApi.createManagedAccount(
    acceptVersion,
    memberGuid,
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


# Delete Managed Account

**This endpoint is deprecated.**

Use this endpoint to delete a partner-managed account according to its unique GUID. If successful, the API will respond with a status of `204 No Content`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async deleteManagedAccount(
  acceptVersion: string,
  accountGuid: string,
  memberGuid: string,
  userGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const acceptVersion = 'v20250224';

const accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

try {
  const response = await managedDataDeprecatedApi.deleteManagedAccount(
    acceptVersion,
    accountGuid,
    memberGuid,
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


# Read Managed Account

**This endpoint is deprecated.**

Use this endpoint to read the attributes of a partner-managed account according to its unique guid.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async readManagedAccount(
  acceptVersion: string,
  accountGuid: string,
  memberGuid: string,
  userGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AccountResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AccountResponseBody`](../../doc/models/account-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

try {
  const response = await managedDataDeprecatedApi.readManagedAccount(
    acceptVersion,
    accountGuid,
    memberGuid,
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


# Update Managed Account

**This endpoint is deprecated.**

Use this endpoint to update the attributes of a partner-managed account according to its unique GUID.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async updateManagedAccount(
  acceptVersion: string,
  accountGuid: string,
  memberGuid: string,
  userGuid: string,
  body: ManagedAccountUpdateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AccountResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedAccountUpdateRequestBody`](../../doc/models/managed-account-update-request-body.md) | Body, Required | Managed account object to be updated (While no single parameter is required, the request body can't be empty). |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AccountResponseBody`](../../doc/models/account-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const body: ManagedAccountUpdateRequestBody = {
};

try {
  const response = await managedDataDeprecatedApi.updateManagedAccount(
    acceptVersion,
    accountGuid,
    memberGuid,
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


# List Managed Transactions

**This endpoint is deprecated.**

This endpoint returns a list of all the partner-managed transactions associated with the specified `account`, scoped through a `user` and a `member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async listManagedTransactions(
  acceptVersion: string,
  accountGuid: string,
  memberGuid: string,
  userGuid: string,
  page?: number,
  fromDate?: string,
  toDate?: string,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransactionsResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `fromDate` | `string \| undefined` | Query, Optional | Filter transactions from this date. This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 120 days ago if not provided. |
| `toDate` | `string \| undefined` | Query, Optional | Filter transactions to this date (at midnight). This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransactionsResponseBody`](../../doc/models/transactions-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const page = 1;

const fromDate = '2024-02-01';

const toDate = '2024-08-28';

const recordsPerPage = 10;

try {
  const response = await managedDataDeprecatedApi.listManagedTransactions(
    acceptVersion,
    accountGuid,
    memberGuid,
    userGuid,
    page,
    fromDate,
    toDate,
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


# Create Managed Transaction

**This endpoint is deprecated.**

Use this endpoint to create a new partner-managed `transaction`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async createManagedTransaction(
  acceptVersion: string,
  accountGuid: string,
  memberGuid: string,
  userGuid: string,
  body: ManagedTransactionCreateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransactionResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedTransactionCreateRequestBody`](../../doc/models/managed-transaction-create-request-body.md) | Body, Required | Managed transaction to be created. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransactionResponseBody`](../../doc/models/transaction-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const body: ManagedTransactionCreateRequestBody = {
};

try {
  const response = await managedDataDeprecatedApi.createManagedTransaction(
    acceptVersion,
    accountGuid,
    memberGuid,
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


# Delete Managed Transaction

**This endpoint is deprecated.**

Use this endpoint to delete the specified partner-managed `transaction`. The endpoint will respond with a status of `204 No Content` without a resource.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async deleteManagedTransaction(
  acceptVersion: string,
  accountGuid: string,
  memberGuid: string,
  transactionGuid: string,
  userGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const acceptVersion = 'v20250224';

const accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const transactionGuid = 'TRN-810828b0-5210-4878-9bd3-f4ce514f90c4';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

try {
  const response = await managedDataDeprecatedApi.deleteManagedTransaction(
    acceptVersion,
    accountGuid,
    memberGuid,
    transactionGuid,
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


# Read Managed Transaction

**This endpoint is deprecated.**

Requests to this endpoint will return the attributes of the specified partner-managed `transaction`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async readManagedTransaction(
  acceptVersion: string,
  accountGuid: string,
  memberGuid: string,
  transactionGuid: string,
  userGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransactionResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransactionResponseBody`](../../doc/models/transaction-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const transactionGuid = 'TRN-810828b0-5210-4878-9bd3-f4ce514f90c4';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

try {
  const response = await managedDataDeprecatedApi.readManagedTransaction(
    acceptVersion,
    accountGuid,
    memberGuid,
    transactionGuid,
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


# Update Managed Transaction

**This endpoint is deprecated.**

Use this endpoint to update the attributes of the specified partner_managed `transaction`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```ts
async updateManagedTransaction(
  acceptVersion: string,
  accountGuid: string,
  memberGuid: string,
  transactionGuid: string,
  userGuid: string,
  body: ManagedTransactionUpdateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TransactionResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedTransactionUpdateRequestBody`](../../doc/models/managed-transaction-update-request-body.md) | Body, Required | Managed transaction object to be updated (While no single parameter is required, the request body can't be empty) |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TransactionResponseBody`](../../doc/models/transaction-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const accountGuid = 'ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const transactionGuid = 'TRN-810828b0-5210-4878-9bd3-f4ce514f90c4';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const body: ManagedTransactionUpdateRequestBody = {
};

try {
  const response = await managedDataDeprecatedApi.updateManagedTransaction(
    acceptVersion,
    accountGuid,
    memberGuid,
    transactionGuid,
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

