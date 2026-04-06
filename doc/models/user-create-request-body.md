
# User Create Request Body

*This model accepts additional fields of type unknown.*

## Structure

`UserCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `user` | [`UserCreateRequest \| undefined`](../../doc/models/user-create-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "user": {
    "email": "email6",
    "id": "id0",
    "is_disabled": false,
    "metadata": "metadata6",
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

