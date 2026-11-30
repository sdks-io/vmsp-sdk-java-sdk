
# Command Result

Result of the command request as sent by the Charge Point to the CPO,
forwarded to the eMSP.

## Structure

`CommandResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Result` | [`CommandResultTypeEnum`](../../doc/models/command-result-type-enum.md) | Required | Result of the command that was sent to the Charge Point. | CommandResultTypeEnum getResult() | setResult(CommandResultTypeEnum result) |
| `Message` | [`List<DisplayText>`](../../doc/models/display-text.md) | Optional | Human-readable description of the reason (if one can be provided), multiple languages can be provided. | List<DisplayText> getMessage() | setMessage(List<DisplayText> message) |

## Example

```java
import com.shell.apitest.models.CommandResult;
import com.shell.apitest.models.CommandResultTypeEnum;
import com.shell.apitest.models.DisplayText;
import java.util.Arrays;

CommandResult commandResult = new CommandResult.Builder(
    CommandResultTypeEnum.REJECTED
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

