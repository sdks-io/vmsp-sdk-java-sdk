
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| url | `UrlEnum` | This variable specifies the type of environment. Environments:<br><br>* `api.shell.com/na/ev` - Production<br>* `api-test.shell.com/na/ev` - TEST<br>*Default*: `UrlEnum.ENUM_APITESTSHELLCOMNAEV` |
| environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| bearerAuthorizationCredentials | [`BearerAuthorizationCredentials`](auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |
| ocpiAuthorizationCredentials | [`OcpiAuthorizationCredentials`](auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |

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

## eMobility VMSP OCPI APIsClient Class

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

### Controllers

| Name | Description | Return Type |
|  --- | --- | --- |
| `getAccountController()` | Provides access to Account controller. | `AccountController` |
| `getCDRsPULLController()` | Provides access to CDRsPULL controller. | `CDRsPULLController` |
| `getCDRsPUSHController()` | Provides access to CDRsPUSH controller. | `CDRsPUSHController` |
| `getCommandsController()` | Provides access to Commands controller. | `CommandsController` |
| `getCommandsCallbackController()` | Provides access to CommandsCallback controller. | `CommandsCallbackController` |
| `getLocationsPULLController()` | Provides access to LocationsPULL controller. | `LocationsPULLController` |
| `getLocationsPUSHController()` | Provides access to LocationsPUSH controller. | `LocationsPUSHController` |
| `getSessionsPULLController()` | Provides access to SessionsPULL controller. | `SessionsPULLController` |
| `getSessionsPUSHController()` | Provides access to SessionsPUSH controller. | `SessionsPUSHController` |
| `getTariffsPULLController()` | Provides access to TariffsPULL controller. | `TariffsPULLController` |
| `getTariffsPUSHController()` | Provides access to TariffsPUSH controller. | `TariffsPUSHController` |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `shutdown()` | Shutdown the underlying HttpClient instance. | `void` |
| `getEnvironment()` | Current API environment. | `Environment` |
| `getUrl()` | This variable specifies the type of environment. Environments:   * `api.shell.com/na/ev` - Production   * `api-test.shell.com/na/ev` - TEST | `UrlEnum` |
| `getHttpClient()` | The HTTP Client instance to use for making HTTP requests. | `HttpClient` |
| `getHttpClientConfig()` | Http Client Configuration instance. | [`ReadonlyHttpClientConfiguration`](../doc/http-client-configuration.md) |
| `getBearerAuthorizationCredentials()` | The credentials to use with BearerAuthorization. | [`BearerAuthorizationCredentials`](auth/oauth-2-bearer-token.md) |
| `getOcpiAuthorizationCredentials()` | The credentials to use with OcpiAuthorization. | [`OcpiAuthorizationCredentials`](auth/custom-header-signature.md) |
| `getBaseUri(Server server)` | Get base URI by current environment | `String` |
| `getBaseUri()` | Get base URI by current environment | `String` |

