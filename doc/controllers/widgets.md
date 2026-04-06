# Widgets

Use the [Request Widget URL](docs.mx.com/api-reference/platform-api/reference/request-widget-url) endpoint to generate a URL that loads one of our widgets.

Many request body parameters only work for some widgets.

For more info, including widget types, see [Widgets Overview](docs.mx.com/api-reference/reference/widgets).

```ts
const widgetsApi = new WidgetsApi(client);
```

## Class Name

`WidgetsApi`

## Methods

* [Request OAuth Window URI](../../doc/controllers/widgets.md#request-oauth-window-uri)
* [Request Widget URL](../../doc/controllers/widgets.md#request-widget-url)


# Request OAuth Window URI

This endpoint will generate an `oauth_window_uri` for the specified `member`.

```ts
async requestOauthWindowUri(
  acceptVersion: string,
  memberIdentifier: string,
  userIdentifier: string,
  clientRedirectUrl?: string,
  enableApp2App?: string,
  referralSource?: string,
  skipAggregation?: boolean,
  uiMessageWebviewUrlScheme?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<OauthWindowResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `clientRedirectUrl` | `string \| undefined` | Query, Optional | A URL that MX will redirect to at the end of OAuth with additional query parameters. Only available with `referral_source=APP`. |
| `enableApp2App` | `string \| undefined` | Query, Optional | This indicates whether OAuth app2app behavior is enabled for institutions that support it. Defaults to `true`. When set to `false`, any `oauth_window_uri` generated will **not** direct the end user to the institution's mobile application. This setting is not persistent. This setting currently only affects Chase institutions. |
| `referralSource` | `string \| undefined` | Query, Optional | Must be either `BROWSER` or `APP` depending on the implementation. Defaults to `BROWSER`. |
| `skipAggregation` | `boolean \| undefined` | Query, Optional | Setting this parameter to `true` will prevent the member from automatically aggregating after being redirected from the authorization page. |
| `uiMessageWebviewUrlScheme` | `string \| undefined` | Query, Optional | A scheme for routing the user back to the application state they were previously in. Only available with `referral_source=APP`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`OauthWindowResponseBody`](../../doc/models/oauth-window-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const memberIdentifier = 'member_identifier8';

const userIdentifier = 'user_identifier6';

const clientRedirectUrl = 'https://{yoursite.com}';

const enableApp2App = 'false';

const referralSource = 'APP';

const skipAggregation = false;

try {
  const response = await widgetsApi.requestOauthWindowUri(
    acceptVersion,
    memberIdentifier,
    userIdentifier,
    clientRedirectUrl,
    enableApp2App,
    referralSource,
    skipAggregation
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


# Request Widget URL

Get an embeddable URL for integrating a widget into your website or app. The URL expires after ten minutes or upon first use, whichever occurs first. You'll need to obtain a new URL each time the page loads or reloads.

Include the `widget_type` in the request body to specify which widget you want to embed—the Connect Widget, a Personal Financial Management widget, or an Insights widget. Some request parameters are specific to certain widget types.

To embed the Connect Widget, set `widget_type` to `connect_widget`.

For a full list of available widget types, see [Widget Types](/api-reference/platform-api/reference/widgets#widget-types).

```ts
async requestWidgetUrl(
  acceptVersion: string,
  userIdentifier: string,
  body: UsersWidgetUrlsRequest,
  acceptLanguage?: string,
  xCallbackPayload?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<WidgetResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `body` | [`UsersWidgetUrlsRequest`](../../doc/models/users-widget-urls-request.md) | Body, Required | The widget_url configuration options. |
| `acceptLanguage` | `string \| undefined` | Header, Optional | The desired language of the widget. |
| `xCallbackPayload` | `string \| undefined` | Header, Optional | The base64 encoded string defined in this header will be returned in the [Member](/resources/webhooks/member/) and [Member Data Updated](/resources/webhooks/member/#member-data-updated) webhooks. This allows you to trace user interactions and workflows initiated externally and internally in the MX Platform. Max 1024 characters. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`WidgetResponseBody`](../../doc/models/widget-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userIdentifier = 'user_identifier6';

const body: UsersWidgetUrlsRequest = {
};

const acceptLanguage = 'en-US';

const xCallbackPayload = '813e50bd-4a7e-4517-b6bb-9eef65a68cbd';

try {
  const response = await widgetsApi.requestWidgetUrl(
    acceptVersion,
    userIdentifier,
    body,
    acceptLanguage,
    xCallbackPayload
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

