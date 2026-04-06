
# Credential Response

*This model accepts additional fields of type unknown.*

## Structure

`CredentialResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `displayOrder` | `number \| null \| undefined` | Optional | - |
| `fieldName` | `string \| null \| undefined` | Optional | - |
| `fieldType` | `string \| null \| undefined` | Optional | - |
| `guid` | `string \| null \| undefined` | Optional | - |
| `label` | `string \| null \| undefined` | Optional | - |
| `type` | `string \| null \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "display_order": 1,
  "field_name": "LOGIN",
  "field_type": "TEXT",
  "guid": "CRD-1ec152cd-e628-e81a-e852-d1e7104624da",
  "label": "Username",
  "type": "TEXT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

