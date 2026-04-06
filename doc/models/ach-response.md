
# Ach Response

*This model accepts additional fields of type unknown.*

## Structure

`AchResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountGuid` | `string \| undefined` | Optional | The unique identifier for an account. Defined by MX. |
| `accountNumberLastFour` | `string \| null \| undefined` | Optional | The last 4 digits of the account number used for the transaction by the Originating Depository Financial Institution (ODFI). |
| `accountType` | [`AccountType \| null \| undefined`](../../doc/models/account-type.md) | Optional | The type of account. Some account types may include subtypes. |
| `achInitiatedAt` | `string \| null \| undefined` | Optional | The date and time when the transaction was initiated by the Originating Depository Financial Institution (ODFI) in ISO 8601 format without timestamp. |
| `clientGuid` | `string \| undefined` | Optional | The unique identifier for the client associated with the insight. Defined by MX. |
| `correctedAccountNumber` | `string \| null \| undefined` | Optional | The account number correction reported by the RDFI. Populate only if the `resolution_code` is `NOTICE_OF_CHANGE`. |
| `correctedRoutingNumber` | `string \| null \| undefined` | Optional | The routing number correction reported by the RDFI. Populated only if the `resolution_code` is `NOTICE_OF_CHANGE`. Must be a valid 9-digit routing number format. |
| `createdAt` | `string \| undefined` | Optional | The date and time the ACH return was created, represented in ISO 8601 format with a timestamp. |
| `guid` | `string \| undefined` | Optional | The unique identifier for the ACH return record. Defined by MX. |
| `id` | `string \| undefined` | Optional | Client-defined identifier for this specific return submission. Allows you to track and reference your requests. |
| `institutionGuid` | `string \| undefined` | Optional | The unique identifier for an institution. Defined by MX. |
| `investigationNotes` | `string \| null \| undefined` | Optional | Notes added by Product Support during investigation of the ACH return. |
| `memberGuid` | `string \| undefined` | Optional | The unique identifier for the member. Defined by MX. |
| `processingErrors` | `string \| null \| undefined` | Optional | Any errors that occurred during processing. |
| `resolutionCode` | `string \| null \| undefined` | Optional | A short, machine-readable code that categorizes the type of resolution or reason for the status. See [Resolution Codes](/api-reference/platform-api/reference/ach-return-fields#resolution-codes) for a complete list. |
| `resolutionDetail` | `string \| null \| undefined` | Optional | A more detailed, human-readable message providing context and next steps related to the `return_status` and `resolution_code`. |
| `resolvedStatusAt` | `string \| null \| undefined` | Optional | Date and time when the return was marked as resolved. |
| `returnCode` | `string \| undefined` | Optional | The associated ACH return codes and notice of change codes (for example, R02, R03, R04, R05, R20, NOC). See [Return Codes](/api-reference/platform-api/reference/ach-return-fields#return-codes) for a complete list |
| `returnNotes` | `string \| null \| undefined` | Optional | Notes that you set to inform MX on internal ACH processing. |
| `returnAccountNumber` | `string \| null \| undefined` | Optional | Incorrect account number used in the ACH transaction. |
| `returnRoutingNumber` | `string \| null \| undefined` | Optional | Incorrect routing number used in the ACH transaction. |
| `returnStatus` | `string \| null \| undefined` | Optional | The current processing status of the ACH return. See [Return Status](/api-reference/platform-api/reference/ach-return-fields#return-status) for a complete list of statuses. |
| `returnedAt` | `string \| null \| undefined` | Optional | The date and time when the return was reported by the Receiving Financial Depository Institution (RDFI) in ISO 8601 format without timestamp. |
| `secCode` | `string \| null \| undefined` | Optional | The three-letter SEC code (Standard Entry Class Code) describing how a payment was authorized (for example, `WEB`). See [SEC Codes](/api-reference/platform-api/reference/ach-return-fields#sec-codes) for a complete list. |
| `startedProcessingAt` | `string \| null \| undefined` | Optional | Date and time when MX started processing the return. |
| `submittedAt` | `string \| null \| undefined` | Optional | Date and time when the record was submitted through the API. |
| `transactionAmount` | `number \| null \| undefined` | Optional | The amount of the transaction. |
| `updatedAt` | `string \| undefined` | Optional | Date and time when the ACH return record was last updated. |
| `userGuid` | `string \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "account_number_last_four": "1234",
  "account_type": "CHECKING",
  "ach_initiated_at": "02/13/2025 18:08:00",
  "client_guid": "CLT-abcd-1234",
  "created_at": "02/13/2025 18:08:00",
  "guid": "ACH-d74cb14f-fd0a-449f-991b-e0362a63d9c6",
  "id": "client_ach_return_id_1234",
  "institution_guid": "INS-34r4f44b-cfge-0f6e-3484-21f47e45tfv7",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "return_code": "R01",
  "return_status": "SUBMITTED",
  "returned_at": "02/13/2025 18:09:00",
  "sec_code": "PPD",
  "transaction_amount": 225.84,
  "updated_at": "null",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

