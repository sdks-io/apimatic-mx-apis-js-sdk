
# Account Number Response

*This model accepts additional fields of type unknown.*

## Structure

`AccountNumberResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountGuid` | `string \| undefined` | Optional | The unique identifier for an account. Defined by MX. |
| `accountNumber` | `string \| null \| undefined` | Optional | The account number associated with the account. This will typically be a masked or partial account number. |
| `guid` | `string \| null \| undefined` | Optional | Unique identifier for the account number. Defined by MX. |
| `institutionNumber` | `string \| null \| undefined` | Optional | The three-digit number identifying a Canadian banking institution. |
| `loanGuarantor` | `string \| null \| undefined` | Optional | The guarantor of the student loan. |
| `loanReferenceNumber` | `string \| null \| undefined` | Optional | The reference number of the student loan. |
| `memberGuid` | `string \| null \| undefined` | Optional | The unique identifier for the member. Defined by MX. |
| `passedValidation` | `boolean \| null \| undefined` | Optional | This indicates whether the account and routing numbers passed MX's internal validity checks. If true, the account and routing/transit numbers are likely (but not guaranteed) to be valid. If false, either the account number, routing/transit number, or both are likely invalid. |
| `routingNumber` | `string \| null \| undefined` | Optional | The routing number for the `account`. |
| `sequenceNumber` | `string \| null \| undefined` | Optional | The sequence number of the student loan. |
| `transitNumber` | `string \| null \| undefined` | Optional | The five-digit number identifying the branch of a Canadian financial institution. |
| `userGuid` | `string \| null \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "account_number": "3331261",
  "guid": "ACN-8899832e-e5b4-42cd-aa25-bbf1dc889a8f",
  "institution_number": "123",
  "loan_guarantor": "U.S. DEPARTMENT OF EDUCATION (123456)",
  "loan_reference_number": "123456789012345",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "passed_validation": true,
  "routing_number": "68899990000000",
  "sequence_number": "1-01",
  "transit_number": "12345",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

