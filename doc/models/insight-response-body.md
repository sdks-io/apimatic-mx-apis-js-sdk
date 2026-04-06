
# Insight Response Body

*This model accepts additional fields of type unknown.*

## Structure

`InsightResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `insight` | [`InsightResponse \| undefined`](../../doc/models/insight-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "insight": {
    "active_at": "active_at8",
    "client_guid": "client_guid8",
    "created_at": "created_at4",
    "cta_clicked_at": "cta_clicked_at0",
    "description": "description6",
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

