
# Tagging Response

*This model accepts additional fields of type unknown.*

## Structure

`TaggingResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `guid` | `string \| null \| undefined` | Optional | The unique identifier for the tagging. Defined by MX. |
| `memberIsManagedByUser` | `boolean \| null \| undefined` | Optional | This indicates whether the member is managed by the user or the MX partner. Members created with the managed member feature will have this field set to `false`. |
| `tagGuid` | `string \| null \| undefined` | Optional | The unique identifier for the tag. Defined by MX. |
| `transactionGuid` | `string \| null \| undefined` | Optional | The unique identifier for the transaction. Defined by MX. |
| `userGuid` | `string \| null \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "guid": "TGN-007f5486-17e1-45fc-8b87-8f03984430fe",
  "member_is_managed_by_user": false,
  "tag_guid": "TAG-40faf068-abb4-405c-8f6a-e883ed541fff",
  "transaction_guid": "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

