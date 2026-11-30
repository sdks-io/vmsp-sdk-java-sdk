
# Price Limit

Price limit with before and after taxes values.

## Structure

`PriceLimit`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BeforeTaxes` | `double` | Required | Price/Cost excluding taxes. | double getBeforeTaxes() | setBeforeTaxes(double beforeTaxes) |
| `AfterTaxes` | `Double` | Optional | Price/Cost including taxes. | Double getAfterTaxes() | setAfterTaxes(Double afterTaxes) |

## Example

```java
import com.shell.apitest.models.PriceLimit;

PriceLimit priceLimit = new PriceLimit.Builder(
    54.34D
)
.afterTaxes(200.96D)
.build();
```

