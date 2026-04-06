
# Processor Account Number Body

*This model accepts additional fields of type unknown.*

## Structure

`ProcessorAccountNumberBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountNumbers` | [`AccountNumber[] \| undefined`](../../doc/models/account-number.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_numbers": [
    {
      "account_guid": "account_guid4",
      "member_guid": "member_guid2",
      "user_guid": "user_guid0",
      "account_number": 50,
      "guid": "guid2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "account_guid": "account_guid4",
      "member_guid": "member_guid2",
      "user_guid": "user_guid0",
      "account_number": 50,
      "guid": "guid2",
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

