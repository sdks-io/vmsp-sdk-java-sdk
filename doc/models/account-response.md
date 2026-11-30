
# Account Response

## Structure

`AccountResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. | int getStatusCode() | setStatusCode(int statusCode) |
| `StatusMessage` | `String` | Optional | An optional status message which may help when debugging. | String getStatusMessage() | setStatusMessage(String statusMessage) |
| `Timestamp` | `LocalDateTime` | Required | The time this message was generated. | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |
| `Data` | [`AccountDetails2`](../../doc/models/account-details-2.md) | Optional | Response data object or list of objects. | AccountDetails2 getData() | setData(AccountDetails2 data) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.AccountDetails2;
import com.shell.apitest.models.AccountResponse;
import com.shell.apitest.models.AccountStateEnum;
import com.shell.apitest.models.AccountStateReasonEnum;
import com.shell.apitest.models.Benefit;
import com.shell.apitest.models.Emaid;
import com.shell.apitest.models.Product;
import com.shell.apitest.models.Status2Enum;
import com.shell.apitest.models.SubscriptionRenewalCadenceEnum;
import com.shell.apitest.models.TypeOfEmaidEnum;
import java.util.Arrays;

AccountResponse accountResponse = new AccountResponse.Builder(
    1000,
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.statusMessage("status_message4")
.data(new AccountDetails2.Builder(
        "account_id2",
        AccountStateEnum.PENDING,
        Arrays.asList(
            new Product.Builder(
                "service_product_id4",
                "service_name8",
                "service_provider_name0",
                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                166.88D
            )
            .subscriptionValidUpto(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
            .subscriptionNextPayment(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
            .subscriptionFee(35.3D)
            .currency("currency8")
            .subscriptionRenewalCadence(SubscriptionRenewalCadenceEnum.QUARTERLY)
            .build()
        ),
        DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
        DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
    )
    .accountStateReason(AccountStateReasonEnum.USER_PENDING_DELETION)
    .benefits(Arrays.asList(
            new Benefit.Builder(
                "benefit_id6",
                "benefit_type4",
                "benefit_unit6",
                "name4",
                128,
                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
            )
            .currency("currency4")
            .cposIncluded(Arrays.asList(
                    "cpos_included8",
                    "cpos_included9"
                ))
            .cposExcluded(Arrays.asList(
                    "cpos_excluded2",
                    "cpos_excluded1",
                    "cpos_excluded0"
                ))
            .initialValue(115.72D)
            .remainingValue(51.92D)
            .build(),
            new Benefit.Builder(
                "benefit_id6",
                "benefit_type4",
                "benefit_unit6",
                "name4",
                128,
                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
            )
            .currency("currency4")
            .cposIncluded(Arrays.asList(
                    "cpos_included8",
                    "cpos_included9"
                ))
            .cposExcluded(Arrays.asList(
                    "cpos_excluded2",
                    "cpos_excluded1",
                    "cpos_excluded0"
                ))
            .initialValue(115.72D)
            .remainingValue(51.92D)
            .build(),
            new Benefit.Builder(
                "benefit_id6",
                "benefit_type4",
                "benefit_unit6",
                "name4",
                128,
                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
                DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
            )
            .currency("currency4")
            .cposIncluded(Arrays.asList(
                    "cpos_included8",
                    "cpos_included9"
                ))
            .cposExcluded(Arrays.asList(
                    "cpos_excluded2",
                    "cpos_excluded1",
                    "cpos_excluded0"
                ))
            .initialValue(115.72D)
            .remainingValue(51.92D)
            .build()
        ))
    .emaids(Arrays.asList(
            new Emaid.Builder(
                "emaid0",
                TypeOfEmaidEnum.APP,
                Status2Enum.ACTIVE
            )
            .vin("vin4")
            .pcid("pcid8")
            .pkiContractStartDate(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
            .pkiContractEndDate(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
            .build()
        ))
    .build())
.build();
```

