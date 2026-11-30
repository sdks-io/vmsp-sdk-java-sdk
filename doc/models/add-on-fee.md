
# Add on Fee

## Structure

`AddOnFee`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | [`ChargeTypeEnum`](../../doc/models/charge-type-enum.md) | Optional | - | ChargeTypeEnum getName() | setName(ChargeTypeEnum name) |
| `Description` | `String` | Optional | Description of the add-on fee | String getDescription() | setDescription(String description) |
| `Amount` | `Double` | Optional | Amount of the add-on fee | Double getAmount() | setAmount(Double amount) |
| `FeeCharged` | `Double` | Optional | Fee charged | Double getFeeCharged() | setFeeCharged(Double feeCharged) |
| `Type` | [`AddOnFeeTypeEnum`](../../doc/models/add-on-fee-type-enum.md) | Optional | - | AddOnFeeTypeEnum getType() | setType(AddOnFeeTypeEnum type) |

## Example

```java
import com.shell.apitest.models.AddOnFee;
import com.shell.apitest.models.AddOnFeeTypeEnum;
import com.shell.apitest.models.ChargeTypeEnum;

AddOnFee addOnFee = new AddOnFee.Builder()
    .name(ChargeTypeEnum.RFID_FEE)
    .description("description6")
    .amount(79.98D)
    .feeCharged(136.92D)
    .type(AddOnFeeTypeEnum.HOURLY)
    .build();
```

