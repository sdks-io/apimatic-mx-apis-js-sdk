
# Processor Owner

*This model accepts additional fields of type unknown.*

## Structure

`ProcessorOwner`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `guid` | `string \| undefined` | Optional | The unique identifier for an account owner. Defined by MX. |
| `ownerName` | `string \| undefined` | Optional | The account owner's name. |
| `address` | `string \| undefined` | Optional | The account owner's street address. |
| `city` | `string \| undefined` | Optional | The account owner's city. |
| `state` | `string \| undefined` | Optional | The account owner's state. |
| `postalCode` | `string \| undefined` | Optional | The account owner's postal code. |
| `country` | `string \| null \| undefined` | Optional | The country name. |
| `email` | `string \| undefined` | Optional | The email address associated with the account. |
| `phone` | `string \| undefined` | Optional | The phone number associated with the account owner. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "guid": "AOW-e9f9cd45-7d14-4fbf-b23c-7f4a6d7671d6",
  "owner_name": "Janita Pollich",
  "address": "3541 Adrian Street",
  "city": "North Kishaberg",
  "state": "Maine",
  "postal_code": "45054-7764",
  "country": "US",
  "email": "example@example.com",
  "phone": "676-932-5861",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

