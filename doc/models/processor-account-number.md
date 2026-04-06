
# Processor Account Number

*This model accepts additional fields of type unknown.*

## Structure

`ProcessorAccountNumber`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountNumber` | `bigint \| undefined` | Optional | The banking account number associated with a particular account. |
| `guid` | `string \| undefined` | Optional | The unique identifier for the account number. Defined by MX. |
| `institutionNumber` | `unknown \| undefined` | Optional | The three-digit number identifying a Canadian banking institution. |
| `loanGuarantor` | `unknown \| undefined` | Optional | The guarantor of the student loan. |
| `loanReferenceNumber` | `unknown \| undefined` | Optional | The reference number for the student loan. |
| `passedValidation` | `unknown \| undefined` | Optional | Indicates whether the account number has passed validation. |
| `routingNumber` | `number \| undefined` | Optional | The routing number for the `account`. |
| `sequenceNumber` | `unknown \| undefined` | Optional | The sequence number for the account. |
| `transitNumber` | `unknown \| undefined` | Optional | The five-digit number identifying the branch of a Canadian financial institution. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_number": 6366816006,
  "guid": "ACN-68c0b681-78c2-4731-9b41-d6e8ae2846cf",
  "passed_validation": true,
  "routing_number": 242564563,
  "institution_number": {
    "key1": "val1",
    "key2": "val2"
  },
  "loan_guarantor": {
    "key1": "val1",
    "key2": "val2"
  },
  "loan_reference_number": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

