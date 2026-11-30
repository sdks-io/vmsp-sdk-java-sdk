
# OCPI Response

OCPI Response envelope wrapping all successful responses.

## Structure

`OCPIResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. | int getStatusCode() | setStatusCode(int statusCode) |
| `StatusMessage` | `String` | Optional | An optional status message which may help when debugging. | String getStatusMessage() | setStatusMessage(String statusMessage) |
| `Timestamp` | `LocalDateTime` | Required | The time this message was generated. | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |
| `Data` | `Object` | Optional | Response data object or list of objects. | Object getData() | setData(Object data) |

## Example

```java
import com.shell.apitest.ApiHelper;
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.OCPIResponse;
import java.io.IOException;

OCPIResponse oCPIResponse = new OCPIResponse.Builder(
    1000,
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.statusMessage("status_message2")
.data(ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}"))
.build();
```

