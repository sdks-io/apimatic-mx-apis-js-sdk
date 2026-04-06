
# Goal Response

*This model accepts additional fields of type unknown.*

## Structure

`GoalResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountGuid` | `string \| undefined` | Optional | The unique identifier for an account. Defined by MX. |
| `amount` | `number \| undefined` | Optional | The amount of the `goal`. |
| `completedAt` | `string \| undefined` | Optional | Date and time the `goal` was completed, represented in ISO 8601 format with a timestamp. |
| `currentAmount` | `number \| undefined` | Optional | The current amount of the `goal`. |
| `goalTypeName` | [`GoalTypeName \| null \| undefined`](../../doc/models/goal-type-name.md) | Optional | The type of goal. Can be `SAVE_AMOUNT` or `PAYOFF`. |
| `guid` | `string \| undefined` | Optional | Unique identifier for the goal. Defined by MX. |
| `hasBeenSpent` | `boolean \| undefined` | Optional | Determines if the goal has been spent. |
| `isComplete` | `boolean \| undefined` | Optional | Determines if the goal is complete. |
| `metadata` | `string \| undefined` | Optional | Additional information you stored about the `goal`. |
| `metaTypeName` | `string \| undefined` | Optional | The category of the `goal`. |
| `name` | `string \| undefined` | Optional | The name of the `goal`. |
| `position` | `number \| undefined` | Optional | The priority of the `goal` in relation to multiple goals. |
| `projectedToCompleteAt` | `string \| undefined` | Optional | Date and time the `goal` is projected to be completed. |
| `targetedToCompleteAt` | `string \| undefined` | Optional | Date and time the `goal` is to complete. Intended for users to set their own goal completion dates. |
| `trackTypeName` | [`TrackTypeName \| undefined`](../../doc/models/track-type-name.md) | Optional | The track of the `goal`. |
| `userGuid` | `string \| undefined` | Optional | The unique identifier for the the user. Defined by MX. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "amount": 4500.0,
  "completed_at": "08/15/2025 10:30:00",
  "current_amount": 1500.0,
  "goal_type_name": "SAVE_AMOUNT",
  "guid": "GOL-f223463-4355-48d0-rce7-fe2rb345617c",
  "has_been_spent": false,
  "is_complete": false,
  "metadata": "Additional information",
  "meta_type_name": "VACATION",
  "name": "Save for Europe",
  "position": 3,
  "projected_to_complete_at": "06/14/2022 16:03:53",
  "targeted_to_complete_at": "2026-12-08 00:00:00.000000",
  "track_type_name": "SAVINGS_TRACK",
  "user_guid": "USR-11141024-90b3-1bce-cac9-c06ced52ab4c",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

