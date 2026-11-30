
# Cdr Dimension

A dimension value for a charging period.

## Structure

`CdrDimension`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Type` | [`CdrDimensionTypeEnum`](../../doc/models/cdr-dimension-type-enum.md) | Required | Defines the type of a CDR dimension. Some of these values are not useful for CDRs,<br>and SHALL therefore only be used in Sessions (marked as Session Only). | CdrDimensionTypeEnum getType() | setType(CdrDimensionTypeEnum type) |
| `Volume` | `double` | Required | Volume of the dimension consumed, measured according to the dimension type. | double getVolume() | setVolume(double volume) |

## Example

```java
import com.shell.apitest.models.CdrDimension;
import com.shell.apitest.models.CdrDimensionTypeEnum;

CdrDimension cdrDimension = new CdrDimension.Builder(
    CdrDimensionTypeEnum.ENERGY,
    237.18D
)
.build();
```

