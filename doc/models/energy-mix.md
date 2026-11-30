
# Energy Mix

This type is used to specify the energy mix and environmental impact of the supplied energy at a location or in a tariff.

## Structure

`EnergyMix`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `IsGreenEnergy` | `boolean` | Required | True if 100% from regenerative sources. (CO2 and nuclear waste is zero) | boolean getIsGreenEnergy() | setIsGreenEnergy(boolean isGreenEnergy) |
| `EnergySources` | [`List<EnergySource>`](../../doc/models/energy-source.md) | Optional | Key-value pairs (enum + percentage) of energy sources of this location's tariff. | List<EnergySource> getEnergySources() | setEnergySources(List<EnergySource> energySources) |
| `EnvironImpact` | [`List<EnvironmentalImpact>`](../../doc/models/environmental-impact.md) | Optional | Key-value pairs (enum + percentage) of nuclear waste and CO2 exhaust of this location's tariff. | List<EnvironmentalImpact> getEnvironImpact() | setEnvironImpact(List<EnvironmentalImpact> environImpact) |
| `SupplierName` | `String` | Optional | Name of the energy supplier, delivering the energy for this location or tariff.<br><br>**Constraints**: *Maximum Length*: `64` | String getSupplierName() | setSupplierName(String supplierName) |
| `EnergyProductName` | `String` | Optional | Name of the energy supplier's product/tariff plan used at this location.<br><br>**Constraints**: *Maximum Length*: `64` | String getEnergyProductName() | setEnergyProductName(String energyProductName) |

## Example

```java
import com.shell.apitest.models.EnergyMix;
import com.shell.apitest.models.EnergySource;
import com.shell.apitest.models.EnergySourceCategoryEnum;
import com.shell.apitest.models.EnvironmentalImpact;
import com.shell.apitest.models.EnvironmentalImpactCategoryEnum;
import java.util.Arrays;

EnergyMix energyMix = new EnergyMix.Builder(
    false
)
.energySources(Arrays.asList(
        new EnergySource.Builder(
            EnergySourceCategoryEnum.COAL,
            123.6D
        )
        .build(),
        new EnergySource.Builder(
            EnergySourceCategoryEnum.COAL,
            123.6D
        )
        .build()
    ))
.environImpact(Arrays.asList(
        new EnvironmentalImpact.Builder(
            EnvironmentalImpactCategoryEnum.NUCLEAR_WASTE,
            199.06D
        )
        .build(),
        new EnvironmentalImpact.Builder(
            EnvironmentalImpactCategoryEnum.NUCLEAR_WASTE,
            199.06D
        )
        .build()
    ))
.supplierName("supplier_name4")
.energyProductName("energy_product_name8")
.build();
```

