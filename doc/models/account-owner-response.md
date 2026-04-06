
# Account Owner Response

*This model accepts additional fields of type unknown.*

## Structure

`AccountOwnerResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountGuid` | `string \| undefined` | Optional | The unique identifier for an account. Defined by MX. |
| `address` | `string \| null \| undefined` | Optional | The account owner's street address. |
| `city` | `string \| null \| undefined` | Optional | The account owner's city. |
| `country` | `string \| null \| undefined` | Optional | The account owner's country. |
| `email` | `string \| undefined` | Optional | The email address associated with the account. |
| `firstName` | `string \| null \| undefined` | Optional | The account owner's first name. This may also include a middle name. This field will be `null` unless name splitting has been enabled. Contact MX to have this feature enabled. |
| `guid` | `string \| null \| undefined` | Optional | Unique identifier for the account owner. Defined by MX. |
| `lastName` | `string \| null \| undefined` | Optional | The last name of the account holder. |
| `memberGuid` | `string \| null \| undefined` | Optional | The unique identifier for the member. Defined by MX. |
| `ownerName` | `string \| null \| undefined` | Optional | The account owner's name. |
| `phone` | `string \| null \| undefined` | Optional | The account owner's phone number. |
| `postalCode` | `string \| null \| undefined` | Optional | The account owner's postal code. |
| `state` | `string \| null \| undefined` | Optional | The account owner's state. |
| `userGuid` | `string \| null \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "address": "3541 Adrian Street",
  "city": "Middlesex",
  "country": "US",
  "email": "example@example.com",
  "first_name": "Josh",
  "guid": "ACO-63dc7714-6fc0-4aa2-a069-c06cdccd1af9",
  "last_name": "Smith",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "owner_name": "Josh Smith",
  "phone": "555-555-5555",
  "postal_code": "00000-0000",
  "state": "VA",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

