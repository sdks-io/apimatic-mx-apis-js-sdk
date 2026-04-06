# Jobs

```ts
const jobsApi = new JobsApi(client);
```

## Class Name

`JobsApi`


# Read Job

Use this endpoint to read the attributes of a specific job.
:::warning
New implementations shouldn't use this endpoint. It is maintained for compatibility with our Nexus API only.
:::

```ts
async readJob(
  acceptVersion: string,
  userIdentifier: string,
  jobGuid: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<JobResponseBody>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `jobGuid` | `string` | Template, Required | The unique identifier for the job. Defined by MX. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`JobResponseBody`](../../doc/models/job-response-body.md).

## Example Usage

```ts
const acceptVersion = 'v20250224';

const userIdentifier = 'user_identifier6';

const jobGuid = 'job_guid6';

try {
  const response = await jobsApi.readJob(
    acceptVersion,
    userIdentifier,
    jobGuid
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```

