
# Tagging Update Request Body

*This model accepts additional fields of type unknown.*

## Structure

`TaggingUpdateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tagging` | [`TaggingUpdateRequest \| undefined`](../../doc/models/tagging-update-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "tagging": {
    "tag_guid": "tag_guid0",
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

