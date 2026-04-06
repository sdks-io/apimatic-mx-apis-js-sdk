
# Geolocation

*This model accepts additional fields of type unknown.*

## Structure

`Geolocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `country` | `string \| null \| undefined` | Optional | The country name. |
| `state` | `string \| undefined` | Optional | - |
| `city` | `string \| null \| undefined` | Optional | The city name. |
| `postalCode` | `string \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "country": "US",
  "state": "UT",
  "city": "North Kishaberg",
  "postal code": "84043",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

