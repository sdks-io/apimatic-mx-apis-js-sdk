
# Reposition Request Body

*This model accepts additional fields of type unknown.*

## Structure

`RepositionRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `goals` | [`RepositionRequest[] \| undefined`](../../doc/models/reposition-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "goals": [
    {
      "guid": "guid4",
      "position": 184,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

