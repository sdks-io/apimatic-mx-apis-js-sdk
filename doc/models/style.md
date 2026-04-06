
# Style

Contains fields to customize the appearance of a widget.

*This model accepts additional fields of type unknown.*

## Structure

`Style`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fontName` | `string` | Required | Sets the widget's font. Pass any Google font to change it. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "font_name": "Roboto",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

