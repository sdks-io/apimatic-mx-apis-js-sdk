
# Member Update Request

*This model accepts additional fields of type unknown.*

## Structure

`MemberUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `backgroundAggregationIsDisabled` | `boolean \| undefined` | Optional | Indicates whether background aggregation is disabled for the `member`. |
| `credentials` | [`CredentialRequest[] \| undefined`](../../doc/models/credential-request.md) | Optional | - |
| `id` | `string \| undefined` | Optional | The unique partner-defined identifier for the member. |
| `metadata` | `string \| undefined` | Optional | Additional information you can store about the `member`. |
| `useCases` | [`UseCase[] \| undefined`](../../doc/models/use-case.md) | Optional | The use case associated with the member. Valid values are `PFM` and/or `MONEY_MOVEMENT`. Only set this if you've met with MX and have opted in to using this field. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "background_aggregation_is_disabled": false,
  "id": "unique_id",
  "metadata": "\\\"credentials_last_refreshed_at\\\": \\\"2015-10-15\\",
  "use_cases": [
    "PFM"
  ],
  "credentials": [
    {
      "guid": "guid0",
      "value": "value8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "guid": "guid0",
      "value": "value8",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "guid": "guid0",
      "value": "value8",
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

