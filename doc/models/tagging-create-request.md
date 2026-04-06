
# Tagging Create Request

*This model accepts additional fields of type unknown.*

## Structure

`TaggingCreateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `tagGuid` | `string` | Required | The unique identifier for the tag. |
| `transactionGuid` | `string` | Required | The unique identifier for the `transaction`. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "tag_guid": "TAG-40faf068-abb4-405c-8f6a-e883ed541fff",
  "transaction_guid": "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

