
# Environmental Impact

Amount of waste produced/emitted per kWh.

## Structure

`EnvironmentalImpact`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Category` | [`EnvironmentalImpactCategoryEnum`](../../doc/models/environmental-impact-category-enum.md) | Required | Categories of environmental impact values. | EnvironmentalImpactCategoryEnum getCategory() | setCategory(EnvironmentalImpactCategoryEnum category) |
| `Amount` | `double` | Required | Amount of this portion in g/kWh. | double getAmount() | setAmount(double amount) |

## Example

```java
import com.shell.apitest.models.EnvironmentalImpact;
import com.shell.apitest.models.EnvironmentalImpactCategoryEnum;

EnvironmentalImpact environmentalImpact = new EnvironmentalImpact.Builder(
    EnvironmentalImpactCategoryEnum.NUCLEAR_WASTE,
    4.6D
)
.build();
```

