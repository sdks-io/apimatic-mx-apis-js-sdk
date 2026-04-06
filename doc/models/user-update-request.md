
# User Update Request

*This model accepts additional fields of type unknown.*

## Structure

`UserUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `email` | `string \| undefined` | Optional | The email address associated with the account. |
| `id` | `string \| undefined` | Optional | The unique partner-defined identifier for the user. |
| `isDisabled` | `boolean \| undefined` | Optional | Indicates whether the user has been disabled. Defaults to `false`. |
| `metadata` | `string \| undefined` | Optional | Additional information you can store about the `user`. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "email": "example@example.com",
  "id": "My-Unique-ID",
  "is_disabled": false,
  "metadata": "{\\\"first_name\\\": \\\"Steven\\\", \\\"last_name\\\": \\\"Universe\\\"}",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

