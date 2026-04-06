
# Authorization Code Request Body

*This model accepts additional fields of type unknown.*

## Structure

`AuthorizationCodeRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorizationCode` | [`AuthorizationCodeRequest \| undefined`](../../doc/models/authorization-code-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "authorization_code": {
    "scope": "scope4",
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

