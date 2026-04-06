
# Oauth Window Response Body

*This model accepts additional fields of type unknown.*

## Structure

`OauthWindowResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `member` | [`OauthWindowResponse \| undefined`](../../doc/models/oauth-window-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "member": {
    "guid": "guid0",
    "oauth_window_uri": "oauth_window_uri4",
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

