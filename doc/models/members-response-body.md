
# Members Response Body

*This model accepts additional fields of type unknown.*

## Structure

`MembersResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `members` | [`MemberResponse[] \| undefined`](../../doc/models/member-response.md) | Optional | - |
| `pagination` | [`PaginationResponse \| undefined`](../../doc/models/pagination-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "members": [
    {
      "aggregated_at": "aggregated_at4",
      "background_aggregation_is_disabled": false,
      "connection_status": "DENIED",
      "connection_status_message": "connection_status_message0",
      "error": {
        "key1": "val1",
        "key2": "val2"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "aggregated_at": "aggregated_at4",
      "background_aggregation_is_disabled": false,
      "connection_status": "DENIED",
      "connection_status_message": "connection_status_message0",
      "error": {
        "key1": "val1",
        "key2": "val2"
      },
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

