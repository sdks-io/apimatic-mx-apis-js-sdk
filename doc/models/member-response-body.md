
# Member Response Body

*This model accepts additional fields of type unknown.*

## Structure

`MemberResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `member` | [`MemberResponse \| undefined`](../../doc/models/member-response.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "member": {
    "aggregated_at": "aggregated_at6",
    "background_aggregation_is_disabled": false,
    "connection_status": "CONNECTED",
    "connection_status_message": "connection_status_message8",
    "error": {
      "key1": "val1",
      "key2": "val2"
    },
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

