
# Benefit

## Structure

`Benefit`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `BenefitId` | `String` | Required | Unique identifier for the benefit. | String getBenefitId() | setBenefitId(String benefitId) |
| `BenefitType` | `String` | Required, Constant | Type of benefit.<br><br>**Value**: `"WALLET"` | String getBenefitType() | setBenefitType(String benefitType) |
| `BenefitUnit` | `String` | Required, Constant | Unit of the benefit.<br><br>**Value**: `"CREDIT"` | String getBenefitUnit() | setBenefitUnit(String benefitUnit) |
| `Name` | `String` | Required | Name of the benefit. | String getName() | setName(String name) |
| `Currency` | `String` | Optional | Currency code, ISO4217. | String getCurrency() | setCurrency(String currency) |
| `Priority` | `int` | Required | Priority level of the benefit. | int getPriority() | setPriority(int priority) |
| `CposIncluded` | `List<String>` | Optional | List of CPO IDs that are included for this benefit. If specified, only these CPOs are eligible. If not specified along with cpos_excluded, all CPOs are included. | List<String> getCposIncluded() | setCposIncluded(List<String> cposIncluded) |
| `CposExcluded` | `List<String>` | Optional | List of CPO IDs that are excluded from this benefit. If specified, all CPOs except these are eligible. | List<String> getCposExcluded() | setCposExcluded(List<String> cposExcluded) |
| `InitialValue` | `Double` | Optional | Initial credit value assigned to the benefit, if applicable. | Double getInitialValue() | setInitialValue(Double initialValue) |
| `RemainingValue` | `Double` | Optional | Remaining credit value associated with the benefit, reflecting what is left for the customer to use. | Double getRemainingValue() | setRemainingValue(Double remainingValue) |
| `ActivatedOn` | `LocalDateTime` | Required | Date when the benefit was activated for the customer in ISO 8601 format. | LocalDateTime getActivatedOn() | setActivatedOn(LocalDateTime activatedOn) |
| `ExpiresOn` | `LocalDateTime` | Required | Expiration date of the benefit, indicating until when it remains valid in ISO 8601 format. | LocalDateTime getExpiresOn() | setExpiresOn(LocalDateTime expiresOn) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.Benefit;
import java.util.Arrays;

Benefit benefit = new Benefit.Builder(
    "ionna-wallet",
    "WALLET",
    "CREDIT",
    "IONNA wallet",
    1,
    DateTimeHelper.fromRfc8601DateTime("2026-01-01T00:00:00Z"),
    DateTimeHelper.fromRfc8601DateTime("2026-12-31T00:00:00Z")
)
.currency("USD")
.cposIncluded(Arrays.asList(
        "ION"
    ))
.cposExcluded(Arrays.asList(
        "TSL"
    ))
.initialValue(300D)
.remainingValue(250D)
.build();
```

