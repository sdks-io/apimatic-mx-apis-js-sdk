
# Microdeposit Verify Request

*This model accepts additional fields of type unknown.*

## Structure

`MicrodepositVerifyRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `depositAmount1` | `number \| undefined` | Optional | The amount of the first microdeposit sent for account verification. |
| `depositAmount2` | `number \| undefined` | Optional | The amount of the second microdeposit sent for account verification. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "deposit_amount_1": 0.12,
  "deposit_amount_2": 0.15,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

