
# Merchant Location Response

*This model accepts additional fields of type unknown.*

## Structure

`MerchantLocationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `city` | `string \| null \| undefined` | Optional | The city name. |
| `country` | `string \| null \| undefined` | Optional | The country name. |
| `createdAt` | `string \| null \| undefined` | Optional | The date and time the merchant was created, represented in ISO 8601 format with a timestamp. |
| `guid` | `string \| null \| undefined` | Optional | The unique identifier for the merchant location. Defined by MX. |
| `latitude` | `number \| null \| undefined` | Optional | The latitude of the location where the transaction occurred. The number is a signed decimal (for example, Rio de Janeiro's latitude is -22.9027800 and Tokyo's latitude is 35.689488). |
| `longitude` | `number \| null \| undefined` | Optional | The longitude of the location where the transaction occurred. The number is a signed decimal (for example, Rio de Janeiro's longitude is -43.2075000 and Tokyo's longitude is 139.691706). |
| `merchantGuid` | `string \| null \| undefined` | Optional | The unique identifier for the merchant. Defined by MX. |
| `phoneNumber` | `string \| null \| undefined` | Optional | The phone number of the merchant location. |
| `postalCode` | `string \| null \| undefined` | Optional | The postal code of the merchant location. |
| `state` | `string \| null \| undefined` | Optional | The state abbreviation of the merchant location. |
| `streetAddress` | `string \| null \| undefined` | Optional | The street address of the merchant location. |
| `updatedAt` | `string \| null \| undefined` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "city": "North Kishaberg",
  "country": "US",
  "created_at": "02/13/2025 18:08:00",
  "guid": "MCL-00024e59-18b5-4d79-b879-2a7896726fea",
  "latitude": 39.5963005,
  "longitude": -104.891588,
  "merchant_guid": "MCH-09466f0a-fb58-9d1a-bae2-2af0afbea621",
  "phone_number": "(303) 689-0728",
  "postal_code": "801121436",
  "state": "CO",
  "street_address": "8547 E Arapahoe Rd, Ste 1",
  "updated_at": "02/13/2025 18:09:00",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

