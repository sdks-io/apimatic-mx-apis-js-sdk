
# Category Create Request Body

*This model accepts additional fields of type unknown.*

## Structure

`CategoryCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `category` | [`CategoryCreateRequest \| undefined`](../../doc/models/category-create-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "category": {
    "metadata": "metadata4",
    "name": "name2",
    "parent_guid": "parent_guid0",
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

