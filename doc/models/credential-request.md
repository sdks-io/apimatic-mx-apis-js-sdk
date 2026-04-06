
# Credential Request

*This model accepts additional fields of type unknown.*

## Structure

`CredentialRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `guid` | `string \| undefined` | Optional | - |
| `value` | `string \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "guid": "CRD-27d0edb8-1d50-5b90-bcbc-be270ca42b9f",
  "value": "password",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

