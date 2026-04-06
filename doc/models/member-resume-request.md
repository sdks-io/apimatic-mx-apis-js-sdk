
# Member Resume Request

*This model accepts additional fields of type unknown.*

## Structure

`MemberResumeRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `challenges` | [`CredentialRequest[] \| undefined`](../../doc/models/credential-request.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "challenges": [
    {
      "guid": "guid2",
      "value": "value0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "guid": "guid2",
      "value": "value0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "guid": "guid2",
      "value": "value0",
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

