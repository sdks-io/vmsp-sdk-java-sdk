
# Getting Started with eMobility VMSP OCPI APIs

## Introduction

eMobility VMSP OCPI APIs. This set of APIs are for North Americas Region. These set of APIs lets you manage

- Find & get list of all EV locations.
- Get updates on the status of the charger on updated locations.
- Manage CDRs (Charge Detail Records).
- Manage tariffs and pricing information.
- Manage accounts and their details.

## Install the Package

Install the SDK by adding the following dependency in your project's pom.xml file:

```xml
<dependency>
  <groupId>io.sdks</groupId>
  <artifactId>vmsp-sdk</artifactId>
  <version>0.0.1</version>
</dependency>
```

You can also view the package at:
https://central.sonatype.com/artifact/io.sdks/vmsp-sdk/0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| url | `UrlEnum` | This variable specifies the type of environment. Environments:<br><br>* `api.shell.com/na/ev` - Production<br>* `api-test.shell.com/na/ev` - TEST<br>*Default*: `UrlEnum.ENUM_APITESTSHELLCOMNAEV` |
| environment | [`Environment`](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| bearerAuthorizationCredentials | [`BearerAuthorizationCredentials`](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |
| ocpiAuthorizationCredentials | [`OcpiAuthorizationCredentials`](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |

The API client can be initialized as follows:

```java
import com.shell.apitest.EMobilityVMSPOCPIAPIsClient;
import com.shell.apitest.Environment;
import com.shell.apitest.authentication.BearerAuthorizationModel;
import com.shell.apitest.authentication.OcpiAuthorizationModel;
import com.shell.apitest.exceptions.ApiException;
import com.shell.apitest.models.UrlEnum;

public class Program {
    public static void main(String[] args) {
        EMobilityVMSPOCPIAPIsClient client = new EMobilityVMSPOCPIAPIsClient.Builder()
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .bearerAuthorizationCredentials(new BearerAuthorizationModel.Builder(
                    "AccessToken"
                )
                .build())
            .ocpiAuthorizationCredentials(new OcpiAuthorizationModel.Builder(
                    "Authorization"
                )
                .build())
            .environment(Environment.PRODUCTION)
            .url(UrlEnum.ENUM_APITESTSHELLCOMNAEV)
            .build();

    }
}
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** |

## Authorization

This API uses the following authentication schemes.

* [`bearerAuthorization (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md)
* [`ocpiAuthorization (Custom Header Signature)`](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/auth/custom-header-signature.md)

## List of APIs

* [CD Rs PULL](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/controllers/cd-rs-pull.md)
* [CD Rs PUSH](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/controllers/cd-rs-push.md)
* [Commands Callback](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/controllers/commands-callback.md)
* [Locations PULL](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/controllers/locations-pull.md)
* [Locations PUSH](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/controllers/locations-push.md)
* [Sessions PULL](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/controllers/sessions-pull.md)
* [Sessions PUSH](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/controllers/sessions-push.md)
* [Tariffs PULL](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/controllers/tariffs-pull.md)
* [Tariffs PUSH](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/controllers/tariffs-push.md)
* [Account](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/controllers/account.md)
* [Commands](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/controllers/commands.md)

## SDK Infrastructure

### Configuration

* [Configuration Interface](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/configuration-interface.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/http-client-configuration.md)
* [HttpClientConfiguration.Builder](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/http-client-configuration-builder.md)
* [HttpProxyConfiguration](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/http-proxy-configuration.md)
* [HttpProxyConfiguration.Builder](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/http-proxy-configuration-builder.md)

### HTTP

* [Headers](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/headers.md)
* [HttpCallback Interface](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/http-callback-interface.md)
* [HttpContext](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/http-context.md)
* [HttpBodyRequest](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/http-body-request.md)
* [HttpRequest](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/api-exception.md)
* [ApiHelper](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/api-helper.md)
* [FileWrapper](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/file-wrapper.md)
* [DateTimeHelper](https://www.github.com/sdks-io/vmsp-sdk-java-sdk/tree/0.0.1/doc/date-time-helper.md)

