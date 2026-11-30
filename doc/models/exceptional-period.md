
# Exceptional Period

Specifies one exceptional period for opening or access hours.

## Structure

`ExceptionalPeriod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PeriodBegin` | `LocalDateTime` | Required | Begin of the exception. In UTC, time_zone field of the Location can be used to convert to local time. | LocalDateTime getPeriodBegin() | setPeriodBegin(LocalDateTime periodBegin) |
| `PeriodEnd` | `LocalDateTime` | Required | End of the exception. In UTC, time_zone field of the Location can be used to convert to local time. | LocalDateTime getPeriodEnd() | setPeriodEnd(LocalDateTime periodEnd) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.ExceptionalPeriod;

ExceptionalPeriod exceptionalPeriod = new ExceptionalPeriod.Builder(
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.build();
```

