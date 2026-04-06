
# Insight Update Request

*This model accepts additional fields of type unknown.*

## Structure

`InsightUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `hasBeenDisplayed` | `boolean \| undefined` | Optional | Indicates whether the insight has been shown to the end user. |
| `isDismissed` | `boolean \| undefined` | Optional | Indicates whether the insight has been dismissed by the user. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "has_been_displayed": false,
  "is_dismissed": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

