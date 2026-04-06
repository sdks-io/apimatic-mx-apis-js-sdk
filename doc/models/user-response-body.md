
# User Response Body

*This model accepts additional fields of type unknown.*

## Structure

`UserResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `user` | [`UserResponse \| undefined`](../../doc/models/user-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "user": {
    "email": "email6",
    "guid": "guid4",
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

