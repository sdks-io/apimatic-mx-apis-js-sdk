
# Tagging Create Request Body

*This model accepts additional fields of type unknown.*

## Structure

`TaggingCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tagging` | [`TaggingCreateRequest \| undefined`](../../doc/models/tagging-create-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "tagging": {
    "tag_guid": "tag_guid0",
    "transaction_guid": "transaction_guid2",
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

