# Taggings

Tags and taggings are two resources in the MX Platform API that, when used together, give end users more control over organizing their transactions.

A tag is a custom label that can be applied to a transaction.

After you create a tag, use it for tagging. This means you should actually apply the tag to a particular transaction.

Together, they're a powerful tool for personalization, customization, and money management.

For a guide on creating a tag and then applying it to a specific transaction with a tagging, see [Custom Tags and Taggings](docs.mx.com/products/experience/pfm/integration-guides/personalization/).

```ts
const taggingsApi = new TaggingsApi(client);
```

## Class Name

`TaggingsApi`

## Methods

* [List Taggings](../../doc/controllers/taggings.md#list-taggings)
* [Create Tagging](../../doc/controllers/taggings.md#create-tagging)
* [Delete Tagging](../../doc/controllers/taggings.md#delete-tagging)
* [Read Tagging](../../doc/controllers/taggings.md#read-tagging)
* [Update Tagging](../../doc/controllers/taggings.md#update-tagging)


# List Taggings

Use this endpoint to retrieve a list of all the taggings associated with a specific user.

```ts
async listTaggings(
  acceptVersion: string,
  userGuid: string,
  page?: number,
  recordsPerPage?: number,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TaggingsResponseBody>>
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TaggingsResponseBody`](../../doc/models/taggings-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const page = 1;

const recordsPerPage = 10;

try {
  const response = await taggingsApi.listTaggings(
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


# Create Tagging

Use this endpoint to create a new association between a tag and a particular transaction, according to their unique GUIDs.

```ts
async createTagging(
  acceptVersion: string,
  userGuid: string,
  body: TaggingCreateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TaggingResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TaggingCreateRequestBody`](../../doc/models/tagging-create-request-body.md) | Body, Required | Tagging object to be created with required parameters (tag_guid and transaction_guid) |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TaggingResponseBody`](../../doc/models/tagging-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const body: TaggingCreateRequestBody = {
};

try {
  const response = await taggingsApi.createTagging(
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


# Delete Tagging

Use this endpoint to delete a tagging according to its unique GUID. If successful, the API will respond with an empty body and a status of 204 NO Content.

```ts
async deleteTagging(
  acceptVersion: string,
  taggingGuid: string,
  userGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `taggingGuid` | `string` | Template, Required | The unique id for a `tagging`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const acceptVersion = 'v20250224';

const taggingGuid = 'TGN-007f5486-17e1-45fc-8b87-8f03984430fe';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

try {
  const response = await taggingsApi.deleteTagging(
    acceptVersion,
    taggingGuid,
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


# Read Tagging

Use this endpoint to read the attributes of a `tagging` according to its unique GUID.

```ts
async readTagging(
  acceptVersion: string,
  taggingGuid: string,
  userGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TaggingResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `taggingGuid` | `string` | Template, Required | The unique id for a `tagging`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TaggingResponseBody`](../../doc/models/tagging-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const taggingGuid = 'TGN-007f5486-17e1-45fc-8b87-8f03984430fe';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

try {
  const response = await taggingsApi.readTagging(
    acceptVersion,
    taggingGuid,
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


# Update Tagging

Use this endpoint to update a tagging.

```ts
async updateTagging(
  acceptVersion: string,
  taggingGuid: string,
  userGuid: string,
  body: TaggingUpdateRequestBody,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TaggingResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `taggingGuid` | `string` | Template, Required | The unique id for a `tagging`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`TaggingUpdateRequestBody`](../../doc/models/tagging-update-request-body.md) | Body, Required | Tagging object to be updated with required parameter (tag_guid) |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TaggingResponseBody`](../../doc/models/tagging-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const taggingGuid = 'TGN-007f5486-17e1-45fc-8b87-8f03984430fe';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const body: TaggingUpdateRequestBody = {
};

try {
  const response = await taggingsApi.updateTagging(
    acceptVersion,
    taggingGuid,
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

