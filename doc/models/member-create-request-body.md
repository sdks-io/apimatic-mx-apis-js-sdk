
# Member Create Request Body

*This model accepts additional fields of type unknown.*

## Structure

`MemberCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientRedirectUrl` | `string \| undefined` | Optional | This determines the redirect destination at the end of OAuth when used with `is_mobile_webview: true` or `oauth_referral_source: 'APP'`. |
| `dataRequest` | [`DataRequest \| undefined`](../../doc/models/data-request.md) | Optional | Contains a products array that specifies the products you want to aggregate. |
| `enableApp2App` | `boolean \| undefined` | Optional | This indicates whether OAuth app2app behavior is enabled for institutions that support it. Defaults to `true`. When set to `false`, any `oauth_window_uri` generated will **not** direct the end user to the institution's mobile application. This setting is not persistent. This setting currently only affects Chase institutions. |
| `member` | [`MemberCreateRequest \| undefined`](../../doc/models/member-create-request.md) | Optional | - |
| `referralSource` | `string \| undefined` | Optional | - |
| `uiMessageWebviewUrlScheme` | `string \| undefined` | Optional | A client-defined scheme used in OAuth redirects in WebViews. Defaults to `mx`. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "client_redirect_url": "https://{yoursite.com}",
  "enable_app2app": false,
  "referral_source": "APP",
  "data_request": {
    "products": [
      "identity_verification"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "member": {
    "background_aggregation_is_disabled": false,
    "credentials": [
      {
        "guid": "guid0",
        "value": "value8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      {
        "guid": "guid0",
        "value": "value8",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      }
    ],
    "id": "id6",
    "institution_code": "institution_code0",
    "is_oauth": false,
    "metadata": "metadata0",
    "use_cases": [
      "MONEY_MOVEMENT"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

