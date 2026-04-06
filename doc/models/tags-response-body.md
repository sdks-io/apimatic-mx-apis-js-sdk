
# Tags Response Body

*This model accepts additional fields of type unknown.*

## Structure

`TagsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tags` | [`TagResponse[] \| undefined`](../../doc/models/tag-response.md) | Optional | - |
| `pagination` | [`PaginationResponse \| undefined`](../../doc/models/pagination-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "tags": [
    {
      "guid": "guid4",
      "name": "name0",
      "user_guid": "user_guid2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "guid": "guid4",
      "name": "name0",
      "user_guid": "user_guid2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "guid": "guid4",
      "name": "name0",
      "user_guid": "user_guid2",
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

