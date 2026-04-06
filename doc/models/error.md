
# Error

*This model accepts additional fields of type unknown.*

## Structure

`Error`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `errorType` | `string \| undefined` | Optional | The type of error that occurred. |
| `errorCode` | `string \| undefined` | Optional | The specific error code. |
| `errorMessage` | `string \| undefined` | Optional | A human-readable message describing the error. |
| `userMessage` | `string \| undefined` | Optional | A human-readable message intended for the end user. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "error_type": "MEMBER",
  "error_code": "REQUEST_FAILED",
  "error_message": "There was an error attempting to process your request. The Member was created but we were unable to fulfill the data request.",
  "user_message": "We're having trouble connecting right now. Please try again later.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

