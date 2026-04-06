# Users

Users represent an end user using the Platform API through your web or mobile app.

Users are created by MX clients and belong to a specific [client](docs.mx.com/products/connectivity/overview/data-architecture/#clients) on the platform.

```ts
const usersApi = new UsersApi(client);
```

## Class Name

`UsersApi`

## Methods

* [List Users](../../doc/controllers/users.md#list-users)
* [Create User](../../doc/controllers/users.md#create-user)
* [Delete User](../../doc/controllers/users.md#delete-user)
* [Read User](../../doc/controllers/users.md#read-user)
* [Update User](../../doc/controllers/users.md#update-user)


# List Users

Use this endpoint to list every user you've created in the MX Platform API.

```ts
async listUsers(
  acceptVersion: string,
  page?: number,
  recordsPerPage?: number,
  id?: string,
  email?: string,
  isDisabled?: boolean,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UsersResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `page` | `number \| undefined` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `number \| undefined` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `id` | `string \| undefined` | Query, Optional | The user `id` to search for. |
| `email` | `string \| undefined` | Query, Optional | The user `email` to search for. |
| `isDisabled` | `boolean \| undefined` | Query, Optional | Search for users that are diabled. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UsersResponseBody`](../../doc/models/users-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const page = 1;

const recordsPerPage = 10;

const id = 'u-12324-abdc';

const email = 'example@example.com';

const isDisabled = true;

try {
  const response = await usersApi.listUsers(
    acceptVersion,
    page,
    recordsPerPage,
    id,
    email,
    isDisabled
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


# Create User

Use this endpoint to create a new user. The API will respond with the newly-created user object if successful, containing a `guid` that you'll set as the `user_guid` in other requests when required. Disabling a user means that accounts and transactions associated with it will not be updated in the background by MX. It will also restrict access to that user’s data until they are no longer disabled.

```ts
async createUser(
  acceptVersion: string,
  body: UserCreateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UserResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`UserCreateRequestBody`](../../doc/models/user-create-request-body.md) | Body, Required | User object to be created. (None of these parameters are required, but the user object cannot be empty) |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UserResponseBody`](../../doc/models/user-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const body: UserCreateRequestBody = {
};

try {
  const response = await usersApi.createUser(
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


# Delete User

Use this endpoint to delete the specified `user`. The response will have a status of `204 No Content` without an object.

:::warning
Deleting a user is permanent. Deleted users can never be restored. For more info, see [Deleting Objects](/api-reference/platform-api/overview/deleting-objects).
:::

```ts
async deleteUser(
  acceptVersion: string,
  accept: string,
  userIdentifier: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accept` | `string` | Header, Required | Specifies the media type expected in the response. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const acceptVersion = 'v20250224';

const accept = 'application/json';

const userIdentifier = 'user_identifier6';

try {
  const response = await usersApi.deleteUser(
    acceptVersion,
    accept,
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


# Read User

Use this endpoint to read the attributes of a specific user.

```ts
async readUser(
  acceptVersion: string,
  userIdentifier: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UserResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UserResponseBody`](../../doc/models/user-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userIdentifier = 'user_identifier6';

try {
  const response = await usersApi.readUser(
    acceptVersion,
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


# Update User

Use this endpoint to update the attributes of the specified user.

```ts
async updateUser(
  acceptVersion: string,
  userIdentifier: string,
  body: UserUpdateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<UserResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `body` | [`UserUpdateRequestBody`](../../doc/models/user-update-request-body.md) | Body, Required | User object to be updated (None of these parameters are required, but the user object cannot be empty.) |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`UserResponseBody`](../../doc/models/user-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userIdentifier = 'user_identifier6';

const body: UserUpdateRequestBody = {
};

try {
  const response = await usersApi.updateUser(
    acceptVersion,
    userIdentifier,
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

