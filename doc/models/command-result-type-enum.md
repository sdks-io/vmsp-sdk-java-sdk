
# Command Result Type Enum

Result of the command that was sent to the Charge Point.

## Enumeration

`CommandResultTypeEnum`

## Fields

| Name |
|  --- |
| `ACCEPTED` |
| `CANCELED_RESERVATION` |
| `EVSE_OCCUPIED` |
| `EVSE_INOPERATIVE` |
| `FAILED` |
| `NOT_SUPPORTED` |
| `REJECTED` |
| `TIMEOUT` |
| `UNKNOWN_RESERVATION` |

## Example

```java
import com.shell.apitest.models.CommandResultTypeEnum;

CommandResultTypeEnum commandResultType = CommandResultTypeEnum.NOT_SUPPORTED;
```

