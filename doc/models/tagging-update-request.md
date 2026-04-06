
# Tagging Update Request

*This model accepts additional fields of type unknown.*

## Structure

`TaggingUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tagGuid` | `string` | Required | The unique identifier for the tagging. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "tag_guid": "TAG-40faf068-abb4-405c-8f6a-e883ed541fff",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

