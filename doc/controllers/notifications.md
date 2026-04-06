# Notifications

You can only use notifications endpoints if you’re using the MX mobile application.

All notifications created through the API will be of notification type `API_NOTIFICATION`, channel `PUSH`, and will not be associated to an entity. No other channels are supported.

The read and list endpoints can return any notification associated with the `user`, including notifications created by MX for other channels besides `PUSH`.

```ts
const notificationsApi = new NotificationsApi(client);
```

## Class Name

`NotificationsApi`

## Methods

* [Create Notification](../../doc/controllers/notifications.md#create-notification)
* [List Notifications](../../doc/controllers/notifications.md#list-notifications)
* [Read Notifications](../../doc/controllers/notifications.md#read-notifications)


# Create Notification

All notifications created through the API will be of notification type `API_NOTIFICATION`, channel `PUSH`, and will not be associated to an entity.  No other channels are supported.  This will only have an effect for clients using an MX mobile application.

```ts
async createNotification(
  userGuid: string,
  acceptVersion: string,
  body: NotificationRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<NotificationResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`NotificationRequestBody`](../../doc/models/notification-request-body.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`NotificationResponseBody`](../../doc/models/notification-response-body.md).

## Example Usage

```ts
const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const acceptVersion = 'v20250224';

const body: NotificationRequestBody = {
};

try {
  const response = await notificationsApi.createNotification(
    userGuid,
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


# List Notifications

All notifications for the user can be listed, including notifications created by MX for other channels besides `PUSH`.

```ts
async listNotifications(
  acceptVersion: string,
  userGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<NotificationsResponseBody>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`NotificationsResponseBody`](../../doc/models/notifications-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await notificationsApi.listNotifications(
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


# Read Notifications

Can pull up any notification associated with the user, including notifications created by MX for other channels besides `PUSH`.

```ts
async readNotifications(
  userGuid: string,
  notificationGuid: string,
  acceptVersion: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<NotificationResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `notificationGuid` | `string` | Template, Required | The unique identifier for notifications. Defined by MX. |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`NotificationResponseBody`](../../doc/models/notification-response-body.md).

## Example Usage

```ts
const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const notificationGuid = 'NTF-b53294f5-2356-4782-9f81-ae064c42b40a';

const acceptVersion = 'v20250224';

try {
  const response = await notificationsApi.readNotifications(
    userGuid,
    notificationGuid,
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

