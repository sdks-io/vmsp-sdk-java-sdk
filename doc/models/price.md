
# Price

Price information with tax details.

## Structure

`Price`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeforeTaxes` | `double` | Required | Price/Cost excluding taxes. | double getBeforeTaxes() | setBeforeTaxes(double beforeTaxes) |
| `Taxes` | [`List<TaxAmount>`](../../doc/models/tax-amount.md) | Optional | All taxes that are applicable to this price and relevant to the receiver of the Session or CDR. | List<TaxAmount> getTaxes() | setTaxes(List<TaxAmount> taxes) |

## Example

```java
import com.shell.apitest.models.Price;
import com.shell.apitest.models.TaxAmount;
import java.util.Arrays;

Price price = new Price.Builder(
    183.82D
)
.taxes(Arrays.asList(
        new TaxAmount.Builder(
            "name0",
            37.12D
        )
        .accountNumber("account_number0")
        .percentage(98.08D)
        .build(),
        new TaxAmount.Builder(
            "name0",
            37.12D
        )
        .accountNumber("account_number0")
        .percentage(98.08D)
        .build()
    ))
.build();
```

