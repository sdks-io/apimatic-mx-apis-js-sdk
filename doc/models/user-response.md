
# User Response

*This model accepts additional fields of type unknown.*

## Structure

`UserResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `email` | `string \| undefined` | Optional | The email address associated with the account. |
| `guid` | `string \| null \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `id` | `string \| null \| undefined` | Optional | The unique partner-defined identifier for the user. |
| `isDisabled` | `boolean \| null \| undefined` | Optional | Indicates whether the user has been disabled. Defaults to `false`. |
| `metadata` | `string \| null \| undefined` | Optional | Additional information you stored about the `user`. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "email": "example@example.com",
  "guid": "USR-d74cb14f-fd0a-449f-991b-e0362a63d9c6",
  "id": "My-Unique-ID",
  "is_disabled": false,
  "metadata": "{\\\"first_name\\\": \\\"Steven\\\", \\\"last_name\\\": \\\"Universe\\\"}",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

