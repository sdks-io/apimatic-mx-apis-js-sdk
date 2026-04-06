
# Getting Started with MX Platform API

## Introduction

The MX Platform API is a powerful, fully-featured API designed to make aggregating and enhancing financial data easy and reliable. It can seamlessly connect your app or website to tens of thousands of financial institutions.

### What's Changed?

Several endpoints, headers, and fields changed in `v20250224`. For more on breaking changes, refer to our [versioning](/api-reference/platform-api/overview/versioning#v20250224) and [migration](/api-reference/platform-api/overview/migration) guides.

### Version Header

Versions are set in the `Accept-Version` header of API requests. Version numbers correspond with the date associated with that version.  The example below uses the version `v20250224`.

```
-H 'Accept: application/json'
-H 'Accept-Version: v20250224'
```

---


## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install apimatic-mx-apis-sdk@0.0.1
```

For additional package details, see the [Npm page for the apimatic-mx-apis-sdk@0.0.1 npm](https://www.npmjs.com/package/apimatic-mx-apis-sdk/v/0.0.1).

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| timeout | `number` | Timeout for API calls.<br>*Default*: `30000` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| logging | [`PartialLoggingOptions`](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/partial-logging-options.md) | Logging Configuration to enable logging |
| basicAuthCredentials | [`BasicAuthCredentials`](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/auth/basic-authentication.md) | The credential object for basicAuth |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md) | The credential object for bearerAuth |

The API client can be initialized as follows:

### Code-Based Client Initialization

```ts
import { Client, Environment, LogLevel } from 'apimatic-mx-apis-sdk';

const client = new Client({
  basicAuthCredentials: {
    username: 'Username',
    password: 'Password'
  },
  bearerAuthCredentials: {
    accessToken: 'AccessToken'
  },
  timeout: 30000,
  environment: Environment.Production,
  logging: {
    logLevel: LogLevel.Info,
    logRequest: {
      logBody: true
    },
    logResponse: {
      logHeaders: true
    }
  },
});
```

### Configuration-Based Client Initialization

```ts
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'apimatic-mx-apis-sdk';

// Provide absolute path for the configuration file
const absolutePath = path.resolve('./config.json');

// Read the configuration file content
const fileContent = fs.readFileSync(absolutePath, 'utf-8');

// Initialize client from JSON configuration content
const client = Client.fromJsonConfig(fileContent);
```

See the [Configuration-Based Client Initialization](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/configuration-based-client-initialization.md) section for details.

### Environment-Based Client Initialization

```ts
import * as dotenv from 'dotenv';
import * as path from 'path';
import * as fs from 'fs';
import { Client } from 'apimatic-mx-apis-sdk';

// Optional - Provide absolute path for the .env file
const absolutePath = path.resolve('./.env');

if (fs.existsSync(absolutePath)) {
  // Load environment variables from .env file
  dotenv.config({ path: absolutePath, override: true });
}

// Initialize client using environment variables
const client = Client.fromEnvironment(process.env);
```

See the [Environment-Based Client Initialization](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/environment-based-client-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** |
| Environment2 | - |

## Authorization

This API uses the following authentication schemes.

* [`basicAuth (Basic Authentication)`](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/auth/basic-authentication.md)
* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Achreturn](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/achreturn.md)
* [Investmentholdings](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/investmentholdings.md)
* [Monthlycashflowprofile](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/monthlycashflowprofile.md)
* [Processortoken](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/processortoken.md)
* [Spendingplan](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/spendingplan.md)
* [Transactionrules](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/transactionrules.md)
* [Verifiablecredentials](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/verifiablecredentials.md)
* [Manageddata Deprecated](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/manageddata-deprecated.md)
* [Accounts](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/accounts.md)
* [Budgets](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/budgets.md)
* [Categories](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/categories.md)
* [Goals](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/goals.md)
* [Insights](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/insights.md)
* [Institutions](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/institutions.md)
* [Members](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/members.md)
* [Merchants](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/merchants.md)
* [Microdeposits](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/microdeposits.md)
* [Notifications](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/notifications.md)
* [Rewards](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/rewards.md)
* [Statements](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/statements.md)
* [Taggings](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/taggings.md)
* [Tags](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/tags.md)
* [Transactions](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/transactions.md)
* [Users](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/users.md)
* [Widgets](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/widgets.md)
* [Jobs](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/controllers/jobs.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/proxy-settings.md)
* [Configuration-Based Client Initialization](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/configuration-based-client-initialization.md)
* [Environment-Based Client Initialization](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/environment-based-client-initialization.md)
* [PartialLoggingOptions](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/partial-logging-options.md)
* [PartialRequestLoggingOptions](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/partial-request-logging-options.md)
* [PartialResponseLoggingOptions](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/partial-response-logging-options.md)
* [LoggerInterface](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/logger-interface.md)

### HTTP

* [HttpRequest](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/api-response.md)
* [ApiError](https://www.github.com/sdks-io/apimatic-mx-apis-js-sdk/tree/0.0.1/doc/api-error.md)

