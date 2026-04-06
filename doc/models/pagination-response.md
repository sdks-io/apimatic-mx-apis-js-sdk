
# Pagination Response

*This model accepts additional fields of type unknown.*

## Structure

`PaginationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currentPage` | `number \| undefined` | Optional | The page delivered by the current response. |
| `perPage` | `number \| undefined` | Optional | The number of records delivered with each page. |
| `totalEntries` | `number \| undefined` | Optional | The total number of records available. |
| `totalPages` | `number \| undefined` | Optional | The total number of pages available. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "current_page": 1,
  "per_page": 25,
  "total_entries": 1,
  "total_pages": 1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

