
# Hours

Opening and access hours of the location.

## Structure

`Hours`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Twentyfourseven` | `boolean` | Required | True to represent 24 hours a day and 7 days a week, except the given exceptions. | boolean getTwentyfourseven() | setTwentyfourseven(boolean twentyfourseven) |
| `RegularHours` | [`List<RegularHours>`](../../doc/models/regular-hours.md) | Optional | Regular hours, weekday-based. Only to be used if twentyfourseven=false, then this field needs to contain at least one RegularHours object. | List<RegularHours> getRegularHours() | setRegularHours(List<RegularHours> regularHours) |
| `ExceptionalOpenings` | [`List<ExceptionalPeriod>`](../../doc/models/exceptional-period.md) | Optional | Exceptions for specified calendar dates, time-range based. Periods the station is operating/accessible. Additional to regular_hours. May overlap regular rules. | List<ExceptionalPeriod> getExceptionalOpenings() | setExceptionalOpenings(List<ExceptionalPeriod> exceptionalOpenings) |
| `ExceptionalClosings` | [`List<ExceptionalPeriod>`](../../doc/models/exceptional-period.md) | Optional | Exceptions for specified calendar dates, time-range based. Periods the station is not operating/accessible. Overwriting regular_hours and exceptional_openings. | List<ExceptionalPeriod> getExceptionalClosings() | setExceptionalClosings(List<ExceptionalPeriod> exceptionalClosings) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.ExceptionalPeriod;
import com.shell.apitest.models.Hours;
import com.shell.apitest.models.RegularHours;
import java.util.Arrays;

Hours hours = new Hours.Builder(
    false
)
.regularHours(Arrays.asList(
        new RegularHours.Builder(
            7,
            "period_begin4",
            "period_end4"
        )
        .build(),
        new RegularHours.Builder(
            7,
            "period_begin4",
            "period_end4"
        )
        .build(),
        new RegularHours.Builder(
            7,
            "period_begin4",
            "period_end4"
        )
        .build()
    ))
.exceptionalOpenings(Arrays.asList(
        new ExceptionalPeriod.Builder(
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
        )
        .build()
    ))
.exceptionalClosings(Arrays.asList(
        new ExceptionalPeriod.Builder(
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
        )
        .build(),
        new ExceptionalPeriod.Builder(
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
        )
        .build(),
        new ExceptionalPeriod.Builder(
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
        )
        .build()
    ))
.build();
```

