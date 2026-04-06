
# Token Response Body

*This model accepts additional fields of type unknown.*

## Structure

`TokenResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tokens` | [`TokenResponse[] \| undefined`](../../doc/models/token-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "tokens": [
    {
      "payment_processor_guid": "payment_processor_guid4",
      "expires_at": "expires_at8",
      "access_token": "access_token6",
      "active": false,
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

