
# Merchant

*This model accepts additional fields of type unknown.*

## Structure

`Merchant`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | The name of the merchant. |
| `guid` | `string \| undefined` | Optional | - |
| `logoUrl` | `string \| undefined` | Optional | The URL for a 100px X 100px logo for the merchant. |
| `websiteUrl` | `string \| undefined` | Optional | URL to the merchant's website. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "name": "MX",
  "guid": "MCH-0c25f895-393c-42a4-9c18-95a0b26d4d84",
  "logo_url": "https://content.mx.com/logos/merchants/MCH-0c25f895-393c-42a4-9c18-95a0b26d4d84.png",
  "website_url": "https://www.example.com",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

