
# Account Owners Response Body

*This model accepts additional fields of type unknown.*

## Structure

`AccountOwnersResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountOwners` | [`AccountOwnerResponse[] \| undefined`](../../doc/models/account-owner-response.md) | Optional | - |
| `pagination` | [`PaginationResponse \| undefined`](../../doc/models/pagination-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_owners": [
    {
      "account_guid": "account_guid0",
      "address": "address0",
      "city": "city4",
      "country": "country8",
      "email": "email2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "pagination": {
    "current_page": 76,
    "per_page": 54,
    "total_entries": 184,
    "total_pages": 88,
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

