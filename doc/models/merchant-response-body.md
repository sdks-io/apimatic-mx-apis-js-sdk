
# Merchant Response Body

*This model accepts additional fields of type unknown.*

## Structure

`MerchantResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant` | [`MerchantResponse \| undefined`](../../doc/models/merchant-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "merchant": {
    "created_at": "created_at2",
    "guid": "guid8",
    "logo_url": "logo_url6",
    "name": "name4",
    "updated_at": "updated_at0",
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

