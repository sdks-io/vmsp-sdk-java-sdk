
# OCPI Command Response

## Structure

`OCPICommandResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StatusCode` | `Integer` | Optional | OCPI status code, any value other than 1000 indicates an error. | Integer getStatusCode() | setStatusCode(Integer statusCode) |

## Example

```java
import com.shell.apitest.models.OCPICommandResponse;

OCPICommandResponse oCPICommandResponse = new OCPICommandResponse.Builder()
    .statusCode(2001)
    .build();
```

