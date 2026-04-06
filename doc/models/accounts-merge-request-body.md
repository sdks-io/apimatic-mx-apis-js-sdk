
# Accounts Merge Request Body

*This model accepts additional fields of type unknown.*

## Structure

`AccountsMergeRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `account` | [`AccountsMergeRequest \| undefined`](../../doc/models/accounts-merge-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account": {
    "account_guids": [
      "account_guids1",
      "account_guids2"
    ],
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

