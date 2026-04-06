
# Insight Update Request Body

*This model accepts additional fields of type unknown.*

## Structure

`InsightUpdateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `insight` | [`InsightUpdateRequest \| undefined`](../../doc/models/insight-update-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "insight": {
    "has_been_displayed": false,
    "is_dismissed": false,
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

