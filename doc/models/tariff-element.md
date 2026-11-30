
# Tariff Element

A Tariff Element is a group of Price Components that share a set of restrictions under
which they apply. That the Price Components share the same restrictions does not mean that
at any time, they either all apply or all do not apply. Applicable Price Components are
looked up separately for each dimension.

## Structure

`TariffElement`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PriceComponents` | [`List<PriceComponent>`](../../doc/models/price-component.md) | Required | List of Price Components that each describe how a certain dimension is priced.<br><br>**Constraints**: *Minimum Items*: `1` | List<PriceComponent> getPriceComponents() | setPriceComponents(List<PriceComponent> priceComponents) |
| `Restrictions` | [`TariffRestrictions`](../../doc/models/tariff-restrictions.md) | Optional | A TariffRestrictions object describes if and when a Tariff Element becomes active or<br>inactive during a Charging Session. These restrictions are not to be interpreted as making<br>the Tariff Element applicable or not applicable for the entire Charging Session. When more<br>than one restriction is set, they are to be treated as a logical AND. | TariffRestrictions getRestrictions() | setRestrictions(TariffRestrictions restrictions) |

## Example

```java
import com.shell.apitest.models.PriceComponent;
import com.shell.apitest.models.TariffDimensionTypeEnum;
import com.shell.apitest.models.TariffElement;
import com.shell.apitest.models.TariffRestrictions;
import java.util.Arrays;

TariffElement tariffElement = new TariffElement.Builder(
    Arrays.asList(
        new PriceComponent.Builder(
            TariffDimensionTypeEnum.CONGESTION_TIME,
            107.9D,
            52
        )
        .vat(186.46D)
        .build()
    )
)
.restrictions(new TariffRestrictions.Builder()
        .startTime("start_time2")
        .endTime("end_time6")
        .startDate("start_date2")
        .endDate("end_date4")
        .minKwh(49.54D)
        .build())
.build();
```

