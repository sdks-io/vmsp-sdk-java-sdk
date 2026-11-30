
# Energy Source

Key-value pairs (enum + percentage) of energy sources. All given values of all categories should add up to 100 percent.

## Structure

`EnergySource`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Source` | [`EnergySourceCategoryEnum`](../../doc/models/energy-source-category-enum.md) | Required | Categories of energy sources. | EnergySourceCategoryEnum getSource() | setSource(EnergySourceCategoryEnum source) |
| `Percentage` | `double` | Required | Percentage of this source (0-100) in the mix. | double getPercentage() | setPercentage(double percentage) |

## Example

```java
import com.shell.apitest.models.EnergySource;
import com.shell.apitest.models.EnergySourceCategoryEnum;

EnergySource energySource = new EnergySource.Builder(
    EnergySourceCategoryEnum.WIND,
    222.64D
)
.build();
```

