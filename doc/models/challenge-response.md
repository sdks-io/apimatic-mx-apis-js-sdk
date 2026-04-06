
# Challenge Response

*This model accepts additional fields of type unknown.*

## Structure

`ChallengeResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fieldName` | `string \| null \| undefined` | Optional | - |
| `guid` | `string \| null \| undefined` | Optional | - |
| `imageData` | `string \| null \| undefined` | Optional | - |
| `imageOptions` | [`ImageOptionResponse[] \| undefined`](../../doc/models/image-option-response.md) | Optional | - |
| `label` | `string \| null \| undefined` | Optional | - |
| `options` | [`OptionResponse[] \| undefined`](../../doc/models/option-response.md) | Optional | - |
| `type` | `string \| null \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "field_name": "Who is this guy?",
  "guid": "CRD-ce76d2e3-86bd-ec4a-ec52-eb53b5194bf5",
  "image_data": "Who is this guy?",
  "label": "Who is this guy?",
  "type": "IMAGE_DATA",
  "image_options": [
    {
      "data_uri": "data_uri0",
      "guid": "guid6",
      "label": "label2",
      "value": "value4",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "data_uri": "data_uri0",
      "guid": "guid6",
      "label": "label2",
      "value": "value4",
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

