
# Category Update Request

*This model accepts additional fields of type unknown.*

## Structure

`CategoryUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `metadata` | `string \| undefined` | Optional | Additional information you can store on the `category`. |
| `name` | `string \| undefined` | Optional | The name of the category. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "metadata": "some metadata",
  "name": "Web shopping",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

