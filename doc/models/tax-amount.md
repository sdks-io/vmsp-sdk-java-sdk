
# Tax Amount

Tax information for a price component.

## Structure

`TaxAmount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | A description of the tax. In countries where a tax name is required like Canada this can be something like "QST". In countries where this is not required, this can be something more generic like "VAT" or "General Sales Tax". | String getName() | setName(String name) |
| `AccountNumber` | `String` | Optional | Tax Account Number of the business entity remitting these taxes. Optional as this is not required in all countries. | String getAccountNumber() | setAccountNumber(String accountNumber) |
| `Percentage` | `Double` | Optional | Tax percentage. Optional as this is not required in all countries. | Double getPercentage() | setPercentage(Double percentage) |
| `Amount` | `double` | Required | The amount of money of this tax that is due. | double getAmount() | setAmount(double amount) |

## Example

```java
import com.shell.apitest.models.TaxAmount;

TaxAmount taxAmount = new TaxAmount.Builder(
    "name8",
    60.3D
)
.accountNumber("account_number8")
.percentage(121.26D)
.build();
```

