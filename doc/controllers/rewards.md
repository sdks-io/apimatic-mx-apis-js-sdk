# Rewards

```ts
const rewardsApi = new RewardsApi(client);
```

## Class Name

`RewardsApi`

## Methods

* [Fetch Rewards](../../doc/controllers/rewards.md#fetch-rewards)
* [List Rewards](../../doc/controllers/rewards.md#list-rewards)
* [Read Rewards](../../doc/controllers/rewards.md#read-rewards)
* [Credit Card](../../doc/controllers/rewards.md#credit-card)


# Fetch Rewards

Calling this endpoint initiates an aggregation-type event which will gather the member's rewards information, as well as account and transaction information. Rewards data is also gathered with daily background aggregations. Member and Rewards guids are defined by MX.

```ts
async fetchRewards(
  acceptVersion: string,
  userIdentifier: string,
  memberIdentifier: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<MemberResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`MemberResponseBody`](../../doc/models/member-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userIdentifier = 'user_identifier6';

const memberIdentifier = 'member_identifier8';

try {
  const response = await rewardsApi.fetchRewards(
    acceptVersion,
    userIdentifier,
    memberIdentifier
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


# List Rewards

Use this endpoint to list all the `rewards` associated with a specified `member`. Member guids are defined by MX.

```ts
async listRewards(
  acceptVersion: string,
  userGuid: string,
  memberGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RewardsResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RewardsResponseBody`](../../doc/models/rewards-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

try {
  const response = await rewardsApi.listRewards(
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


# Read Rewards

Use this endpoint to read a specific `reward` based on its unique GUID. Member and Rewards guids are defined by MX.

```ts
async readRewards(
  acceptVersion: string,
  userGuid: string,
  memberGuid: string,
  rewardGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RewardResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `rewardGuid` | `string` | Template, Required | The unique identifier for the rewards. Defined by MX. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RewardResponseBody`](../../doc/models/reward-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userGuid = 'USR-fa7537f3-48aa-a683-a02a-b18940482f54';

const memberGuid = 'MBR-7c6f361b-e582-15b6-60c0-358f12466b4b';

const rewardGuid = 'RWD-fa7537f3-48aa-a683-a02a-b324322f54';

try {
  const response = await rewardsApi.readRewards(
    acceptVersion,
    userGuid,
    memberGuid,
    rewardGuid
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


# Credit Card

This endpoint returns the specified `credit_card_product` according to the unique GUID.

```ts
async creditCard(
  acceptVersion: string,
  creditCardProductGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CreditCardProductResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `creditCardProductGuid` | `string` | Template, Required | The required `credit_card_product_guid` can be found on the `account` object. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CreditCardProductResponse`](../../doc/models/credit-card-product-response.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const creditCardProductGuid = 'credit_card_product_guid';

try {
  const response = await rewardsApi.creditCard(
    acceptVersion,
    creditCardProductGuid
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

