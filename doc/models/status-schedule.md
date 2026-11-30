
# Status Schedule

This type is used to schedule status periods in the future. The eMSP can provide this information to the EV user for trip planning purposes. A period MAY have no end.

## Structure

`StatusSchedule`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PeriodBegin` | `LocalDateTime` | Required | Begin of the scheduled period. | LocalDateTime getPeriodBegin() | setPeriodBegin(LocalDateTime periodBegin) |
| `PeriodEnd` | `LocalDateTime` | Optional | End of the scheduled period, if known. | LocalDateTime getPeriodEnd() | setPeriodEnd(LocalDateTime periodEnd) |
| `Status` | [`StatusEnum`](../../doc/models/status-enum.md) | Required | The status of an EVSE. | StatusEnum getStatus() | setStatus(StatusEnum status) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.StatusEnum;
import com.shell.apitest.models.StatusSchedule;

StatusSchedule statusSchedule = new StatusSchedule.Builder(
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
    StatusEnum.RESERVED
)
.periodEnd(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
.build();
```

