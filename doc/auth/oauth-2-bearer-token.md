
# OAuth 2 Bearer token



Documentation for accessing and setting credentials for bearerAuthorization.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| AccessToken | `String` | The OAuth 2.0 Access Token to use for API requests. | `accessToken` | `getAccessToken()` |



**Note:** Auth credentials can be set using `bearerAuthorizationCredentials` in the client builder and accessed through `getBearerAuthorizationCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```java
import com.shell.apitest.EMobilityVMSPOCPIAPIsClient;
import com.shell.apitest.authentication.BearerAuthorizationModel;

public class Program {
    public static void main(String[] args) {
        EMobilityVMSPOCPIAPIsClient client = new EMobilityVMSPOCPIAPIsClient.Builder()
            .bearerAuthorizationCredentials(new BearerAuthorizationModel.Builder(
                    "AccessToken"
                )
                .build())
            .build();
    }
}
```


