
# Merchant Response

*This model accepts additional fields of type unknown.*

## Structure

`MerchantResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `createdAt` | `string \| null \| undefined` | Optional | The date and time the merchant was created, represented in ISO 8601 format with a timestamp. |
| `guid` | `string \| null \| undefined` | Optional | The unique identifier for the merchant. Defined by MX. |
| `logoUrl` | `string \| null \| undefined` | Optional | The URL for a 100px X 100px logo for the merchant. |
| `name` | `string \| null \| undefined` | Optional | The name of the merchant. |
| `updatedAt` | `string \| null \| undefined` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `websiteUrl` | `string \| null \| undefined` | Optional | URL to the merchant's website. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "created_at": "02/13/2025 18:08:00",
  "guid": "MCH-7ed79542-884d-2b1b-dd74-501c5cc9d25b",
  "logo_url": "https://s3.amazonaws.com/MD_Assets/merchant_logos/comcast.png",
  "name": "Comcast",
  "updated_at": "02/13/2025 18:09:00",
  "website_url": "https://www.example.com",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

