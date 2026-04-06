
# Member Response with Job Error

*This model accepts additional fields of type unknown.*

## Structure

`MemberResponseWithJobError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `aggregatedAt` | `string \| null \| undefined` | Optional | The date and time the most recent aggregation-type job was started, given in ISO 8601 format with a time component.<br><br>A job will automatically be started when a member is created or its credentials are updated, unless the `skip_aggregation` parameter is used.<br><br>Jobs can also be started via manual aggregations, background aggregations, API endpoints, or when opening an MX widget.<br><br>A job can be a normal aggregation, or a premium job such as identification, verification, fetching statements, or fetching an extended transaction history.<br><br>If a member is deleted and then re-created with the `skip_aggregation` parameter set to `true` or if it is re-created within the throttle window (typically three hours), the previous value will be returned. |
| `backgroundAggregationIsDisabled` | `boolean \| undefined` | Optional | Indicates whether background aggregation is disabled for the `member`. |
| `connectionStatus` | [`ConnectionStatus \| null \| undefined`](../../doc/models/connection-status.md) | Optional | The status of a user's connection to an institution. See [Member Connection Status](/api-reference/platform-api/reference/members#member-connection-statuses). |
| `connectionStatusMessage` | `string \| null \| undefined` | Optional | A human-readable message describing the connection status. See [Member Connection Status](/api-reference/platform-api/reference/members#member-connection-statuses). |
| `error` | [`Error \| null \| undefined`](../../doc/models/error.md) | Optional | - |
| `guid` | `string \| null \| undefined` | Optional | The unique identifier for the member. Defined by MX. |
| `id` | `string \| null \| undefined` | Optional | The unique partner-defined identifier for the member. |
| `institutionCode` | `string \| null \| undefined` | Optional | The code identifying a financial institution. |
| `institutionGuid` | `string \| undefined` | Optional | The unique identifier for the institution. Defined by MX. |
| `isBeingAggregated` | `boolean \| null \| undefined` | Optional | Indicates whether the member was being aggregated at the time of the request. |
| `isManagedByUser` | `boolean \| null \| undefined` | Optional | Indicates whether the member is managed by the user or the MX partner. Members created with the managed member feature will have this field set to `false`. |
| `isManual` | `boolean \| null \| undefined` | Optional | Indicates whether the transaction was manually created or belongs to a manual account. |
| `isOauth` | `boolean \| null \| undefined` | Optional | Indicates whether the member uses OAuth to authenticate. Defaults to `false`. |
| `metadata` | `string \| null \| undefined` | Optional | Additional information you stored about the `member`. |
| `mostRecentJobDetailCode` | `number \| null \| undefined` | Optional | (Deprecated) This field is no longer used and will be removed at a future date. |
| `mostRecentJobDetailText` | `boolean \| null \| undefined` | Optional | (Deprecated) This field is no longer used and will be removed at a future date. |
| `mostRecentJobGuid` | `string \| null \| undefined` | Optional | The unique identifier for the most recent job. Defined by MX. |
| `name` | `string \| null \| undefined` | Optional | The name of the `member`. |
| `needsUpdatedCredentials` | `boolean \| null \| undefined` | Optional | Internal field used by MX in some circumstances. When set to `true`, MX will not attempt to aggregate the member. It will be set to `false` automatically when the member's credentials are updated. |
| `oauthWindowUri` | `string \| null \| undefined` | Optional | When connecting a member using OAuth, this field will contain the URL to send the user to in order to authenticate, otherwise it will be blank. |
| `successfullyAggregatedAt` | `string \| null \| undefined` | Optional | The date and time when the member was last successfully aggregated, represented in ISO 8601 format with a timestamp. |
| `useCases` | [`UseCase[] \| undefined`](../../doc/models/use-case.md) | Optional | The use case associated with the member. Valid values are `PFM` and/or `MONEY_MOVEMENT`. Only set this if you've met with MX and have opted in to using this field. |
| `userGuid` | `string \| null \| undefined` | Optional | The unique identifier for the user. Defined by MX. |
| `userId` | `string \| null \| undefined` | Optional | The unique partner-defined identifier for the user. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "aggregated_at": "10/13/2016 18:07:57",
  "background_aggregation_is_disabled": false,
  "connection_status": "CONNECTED",
  "connection_status_message": "Connected to MX Bank",
  "guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "id": "unique_id",
  "institution_code": "mxbank",
  "institution_guid": "INST-12345678-90ab-cdef-1234-567890abcdef",
  "is_being_aggregated": false,
  "is_managed_by_user": false,
  "is_manual": false,
  "is_oauth": false,
  "metadata": "\\\"credentials_last_refreshed_at\\\": \\\"2015-10-15\\",
  "most_recent_job_guid": "JOB-12345678-90ab-cdef-1234-567890abcdef",
  "name": "MX Bank",
  "needs_updated_credentials": false,
  "oauth_window_uri": "https://mxbank.mx.com/oauth/authorize?client_id=b8OikQ4Ep3NuSUrQ13DdvFuwpNx-qqoAsJDVAQCyLkQ&redirect_uri=https%3A%2F%2Fint-app.moneydesktop.com%2Foauth%2Fredirect_from&response_type=code&scope=openid&state=d745bd4ee6f0f9c184757f574bcc2df2",
  "successfully_aggregated_at": "10/13/2016 17:57:38",
  "use_cases": [
    "PFM"
  ],
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "user_id": "u-1234",
  "error": {
    "error_type": "error_type2",
    "error_code": "error_code6",
    "error_message": "error_message6",
    "user_message": "user_message2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

