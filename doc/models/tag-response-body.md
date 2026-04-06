
# Tag Response Body

*This model accepts additional fields of type unknown.*

## Structure

`TagResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tag` | [`TagResponse \| undefined`](../../doc/models/tag-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "tag": {
    "guid": "guid0",
    "name": "name6",
    "user_guid": "user_guid8",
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

