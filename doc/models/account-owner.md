
# Account Owner

*This model accepts additional fields of type unknown.*

## Structure

`AccountOwner`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountGuid` | `string \| undefined` | Optional | The unique identifier for an account. Defined by MX. |
| `memberGuid` | `string \| undefined` | Optional | The unique identifier for the member. Defined by MX. |
| `userGuid` | `string \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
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
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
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

