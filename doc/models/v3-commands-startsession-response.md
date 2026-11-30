
# V3 Commands STARTSESSION Response

## Structure

`V3CommandsSTARTSESSIONResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. | int getStatusCode() | setStatusCode(int statusCode) |
| `StatusMessage` | `String` | Optional | An optional status message which may help when debugging. | String getStatusMessage() | setStatusMessage(String statusMessage) |
| `Timestamp` | `LocalDateTime` | Required | The time this message was generated. | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |
| `Data` | [`CommandResponse1`](../../doc/models/command-response-1.md) | Optional | Response data object or list of objects. | CommandResponse1 getData() | setData(CommandResponse1 data) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.CommandResponse1;
import com.shell.apitest.models.CommandResponseTypeEnum;
import com.shell.apitest.models.DisplayText;
import com.shell.apitest.models.V3CommandsSTARTSESSIONResponse;
import java.util.Arrays;

V3CommandsSTARTSESSIONResponse v3CommandsSTARTSESSIONResponse = new V3CommandsSTARTSESSIONResponse.Builder(
    1000,
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.statusMessage("status_message8")
.data(new CommandResponse1.Builder(
        CommandResponseTypeEnum.ACCEPTED,
        58
    )
    .message(Arrays.asList(
            new DisplayText.Builder(
                "language2",
                "text0"
            )
            .build(),
            new DisplayText.Builder(
                "language2",
                "text0"
            )
            .build(),
            new DisplayText.Builder(
                "language2",
                "text0"
            )
            .build()
        ))
    .build())
.build();
```

