
# Custom Header Signature



Documentation for accessing and setting credentials for ocpiAuthorization.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| Authorization | `String` | A fixed token header. Format `Token <token_value>`. | `authorization` | `getAuthorization()` |



**Note:** Auth credentials can be set using `ocpiAuthorizationCredentials` in the client builder and accessed through `getOcpiAuthorizationCredentials` method in the client instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```java
import com.shell.apitest.EMobilityVMSPOCPIAPIsClient;
import com.shell.apitest.authentication.OcpiAuthorizationModel;

public class Program {
    public static void main(String[] args) {
        EMobilityVMSPOCPIAPIsClient client = new EMobilityVMSPOCPIAPIsClient.Builder()
            .ocpiAuthorizationCredentials(new OcpiAuthorizationModel.Builder(
                    "Authorization"
                )
                .build())
            .build();
    }
}
```


