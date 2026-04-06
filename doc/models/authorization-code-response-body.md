
# Authorization Code Response Body

*This model accepts additional fields of type unknown.*

## Structure

`AuthorizationCodeResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `authorizationCode` | [`AuthorizationCodeResponse \| undefined`](../../doc/models/authorization-code-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "authorization_code": {
    "code": "code6",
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

