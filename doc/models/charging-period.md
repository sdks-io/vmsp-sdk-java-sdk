
# Charging Period

A Charging Period consists of a start timestamp and a list of possible values that influence
this period, for example: amount of energy charged this period, maximum current during this
period etc.

## Structure

`ChargingPeriod`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StartDateTime` | `LocalDateTime` | Required | Start timestamp of the charging period. A period ends when the next period starts. The last period ends when the session ends. | LocalDateTime getStartDateTime() | setStartDateTime(LocalDateTime startDateTime) |
| `Dimensions` | [`List<CdrDimension>`](../../doc/models/cdr-dimension.md) | Required | List of relevant values for this charging period.<br><br>**Constraints**: *Minimum Items*: `1` | List<CdrDimension> getDimensions() | setDimensions(List<CdrDimension> dimensions) |
| `TariffId` | `String` | Optional | Unique identifier of the Tariff that is relevant for this Charging Period. If not provided, no Tariff is relevant during this period.<br><br>**Constraints**: *Maximum Length*: `64` | String getTariffId() | setTariffId(String tariffId) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.CdrDimension;
import com.shell.apitest.models.CdrDimensionTypeEnum;
import com.shell.apitest.models.ChargingPeriod;
import java.util.Arrays;

ChargingPeriod chargingPeriod = new ChargingPeriod.Builder(
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
    Arrays.asList(
        new CdrDimension.Builder(
            CdrDimensionTypeEnum.MAX_POWER,
            148.9D
        )
        .build()
    )
)
.tariffId("tariff_id0")
.build();
```

