
# Command Response

The CommandResponse object is sent in the HTTP response body.
It contains the direct response from the CPO, not the response from the Charge Point.

## Structure

`CommandResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Result` | [`CommandResponseTypeEnum`](../../doc/models/command-response-type-enum.md) | Required | Response to the command request from the eMSP to the CPO. | CommandResponseTypeEnum getResult() | setResult(CommandResponseTypeEnum result) |
| `Timeout` | `int` | Required | Timeout for this command in seconds. When the Result is not received within this timeout, the eMSP can assume that the message might never be sent. | int getTimeout() | setTimeout(int timeout) |
| `Message` | [`List<DisplayText>`](../../doc/models/display-text.md) | Optional | Human-readable description of the result (if one can be provided), multiple languages can be provided. | List<DisplayText> getMessage() | setMessage(List<DisplayText> message) |

## Example

```java
import com.shell.apitest.models.CommandResponse;
import com.shell.apitest.models.CommandResponseTypeEnum;
import com.shell.apitest.models.DisplayText;
import java.util.Arrays;

CommandResponse commandResponse = new CommandResponse.Builder(
    CommandResponseTypeEnum.NOT_SUPPORTED,
    44
)
.message(Arrays.asList(
        new DisplayText.Builder(
            "language2",
            "text0"
        )
        .build()
    ))
.build();
```

