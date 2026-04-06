
# Managed Member Create Request

*This model accepts additional fields of type unknown.*

## Structure

`ManagedMemberCreateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | The unique partner-defined identifier for the member. |
| `institutionCode` | `string` | Required | The code identifying a financial institution. |
| `metadata` | `string \| undefined` | Optional | Additional information you can store about the `member`. |
| `name` | `string \| undefined` | Optional | The name of the `member`. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": "member123",
  "institution_code": "mxbank",
  "metadata": "some metadata",
  "name": "MX Bank",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

