
# Regular Hours

Regular recurring operation or access hours.

## Structure

`RegularHours`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Weekday` | `int` | Required | Number of day in the week, from Monday (1) till Sunday (7).<br><br>**Constraints**: `>= 1`, `<= 7` | int getWeekday() | setWeekday(int weekday) |
| `PeriodBegin` | `String` | Required | Begin of the regular period, in local time, given in hours and minutes. Must be in 24h format with leading zeros. Example "18:15".<br><br>**Constraints**: *Pattern*: `^([0-1][0-9]\|2[0-3]):[0-5][0-9]$` | String getPeriodBegin() | setPeriodBegin(String periodBegin) |
| `PeriodEnd` | `String` | Required | End of the regular period, in local time, syntax as for period_begin. Must be later than period_begin.<br><br>**Constraints**: *Pattern*: `^([0-1][0-9]\|2[0-3]):[0-5][0-9]$` | String getPeriodEnd() | setPeriodEnd(String periodEnd) |

## Example

```java
import com.shell.apitest.models.RegularHours;

RegularHours regularHours = new RegularHours.Builder(
    7,
    "period_begin6",
    "period_end6"
)
.build();
```

