
# Institution Response

*This model accepts additional fields of type unknown.*

## Structure

`InstitutionResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string \| null \| undefined` | Optional | The code identifying a financial institution. |
| `createdAt` | `string \| undefined` | Optional | The date and time the institution was created, represented in ISO 8601 format with a timestamp. |
| `forgotPasswordUrl` | `string \| null \| undefined` | Optional | URL for the forgot password page of the institution. |
| `forgotUsernameUrl` | `string \| null \| undefined` | Optional | URL for the forgot username page of the institution. |
| `guid` | `string \| undefined` | Optional | The unique identifier for the institution. Defined by MX. |
| `instructionalText` | `string \| null \| undefined` | Optional | Render this text when end users are asked for their credentials, as it helps end users provide the correct credentials when creating a new member. May contain `<a></a>` tags to link to explanatory material. |
| `instructionalTextSteps` | `string[] \| null \| undefined` | Optional | An array of instructional steps that may contain html elements. |
| `isDisabledByClient` | `boolean \| null \| undefined` | Optional | Indicates whether the institution is disabled by the client. |
| `isHidden` | `boolean \| undefined` | Optional | If the institution is available for creating new member connections, this field will be `false`. Otherwise, this field will be `true`. |
| `isoCountryCode` | [`IsoCountryCode \| undefined`](../../doc/models/iso-country-code.md) | Optional | The ISO country code associated with the institution. |
| `mediumLogoUrl` | `string \| null \| undefined` | Optional | The URL for a 100px X 100px logo for each `institution`. A generic logo is returned for institutions that don't have one. |
| `name` | `string \| null \| undefined` | Optional | The name of the institution. |
| `smallLogoUrl` | `string \| null \| undefined` | Optional | The URL for a 50px X 50px logo for each `institution`. A generic logo is returned for institutions that don't have one. |
| `supportedProducts` | [`SupportedProduct[] \| undefined`](../../doc/models/supported-product.md) | Optional | - |
| `supportsOauth` | `boolean \| null \| undefined` | Optional | If true, this indicates that the institution supports OAuth and that you have been properly registered for OAuth with that institution. |
| `supportsTaxDocument` | `boolean \| null \| undefined` | Optional | This indicates whether the institution supports tax documents. |
| `troubleSigningInUrl` | `string \| null \| undefined` | Optional | The URL of the institution for helping users troubleshoot any other sign-in issue. |
| `url` | `string \| null \| undefined` | Optional | The URL for an institution's website. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "code": "mxbank",
  "created_at": "02/13/2025 18:08:00",
  "forgot_password_url": "https://example.url.mxbank.com/forgot-password",
  "forgot_username_url": "https://example.url.mxbank.com/forgot-username",
  "guid": "INS-1572a04c-912b-59bf-5841-332c7dfafaef",
  "instructional_text": "Some instructional text <a href=\"https://example.url.mxbank.com/instructions\" id=\"instructional_text\">for end users</a>.",
  "instructional_text_steps": [
    "Step 1: Do this.",
    "Step 2: Do that."
  ],
  "is_disabled_by_client": false,
  "is_hidden": true,
  "iso_country_code": "US",
  "medium_logo_url": "https://content.moneydesktop.com/storage/MD_Assets/Ipad%20Logos/100x100/default_100x100.png",
  "name": "MX Bank",
  "small_logo_url": "https://content.moneydesktop.com/storage/MD_Assets/Ipad%20Logos/50x50/default_50x50.png",
  "supports_oauth": true,
  "supports_tax_document": true,
  "trouble_signing_in_url": "https://example.url.mxbank.com/login-trouble",
  "url": "https://www.mxbank.com",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

