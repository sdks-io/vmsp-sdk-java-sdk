
# Account Details

## Structure

`AccountDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `AccountId` | `String` | Required | Unique identifier for the account | String getAccountId() | setAccountId(String accountId) |
| `AccountState` | [`AccountStateEnum`](../../doc/models/account-state-enum.md) | Required | Current state of the account:<br><br>* PENDING: user data stored at Shell (after accepting Shell terms → also trigger account linking with GCDM), but account creation flow not finished (e.g. payment setup not completed) → on new webscreens link out, redirect customer directly to pending account creation step<br>* ACTIVE: user creation fully finished, e.g. also payment method added<br>* BLOCKED: user account blocked due to terms updated, pending deletion, payment invalid (CC deleted or expired) | AccountStateEnum getAccountState() | setAccountState(AccountStateEnum accountState) |
| `AccountStateReason` | [`AccountStateReasonEnum`](../../doc/models/account-state-reason-enum.md) | Optional | Reason for the current account state:<br><br>* UNKNOWN: Used for unknown reasons when account_state is BLOCKED - Maps to status_code 2904<br>* USER_PENDING_DELETION: Oauth2OemUserDetails.pendingDeletion is true - user pending deletion - Maps to status_code 2900<br>* USER_TERMS_NOT_ACCEPTED: User has not accepted terms and conditions - Maps to status_code 2903<br>* PAYMENT_METHOD_NOT_SET_UP: Payment method not configured in payment system - Maps to status_code 2906<br>* PAYMENT_METHOD_CARD_EXPIRED: Payment card has expired - Maps to status_code 2907<br>* EMAID_NOT_CREATED: EMAID not created - Maps to status_code 2908<br>* PAYMENT_FAILED: Account in blocked state due to payment collection failure - Maps to status_code 2910<br><br>The field is undefined: No specific reason (returned with status_code 1000 when account_state is ACTIVE, or 2902 when PENDING) | AccountStateReasonEnum getAccountStateReason() | setAccountStateReason(AccountStateReasonEnum accountStateReason) |
| `Products` | [`List<Product>`](../../doc/models/product.md) | Required | - | List<Product> getProducts() | setProducts(List<Product> products) |
| `Benefits` | [`List<Benefit>`](../../doc/models/benefit.md) | Optional | - | List<Benefit> getBenefits() | setBenefits(List<Benefit> benefits) |
| `Emaids` | [`List<Emaid>`](../../doc/models/emaid.md) | Optional | - | List<Emaid> getEmaids() | setEmaids(List<Emaid> emaids) |
| `CreatedAt` | `LocalDateTime` | Required | Timestamp when the account was created. | LocalDateTime getCreatedAt() | setCreatedAt(LocalDateTime createdAt) |
| `UpdatedAt` | `LocalDateTime` | Required | Timestamp when the account was last updated. In initial account creation, same as created_at. | LocalDateTime getUpdatedAt() | setUpdatedAt(LocalDateTime updatedAt) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.AccountDetails;
import com.shell.apitest.models.AccountStateEnum;
import com.shell.apitest.models.AccountStateReasonEnum;
import com.shell.apitest.models.Benefit;
import com.shell.apitest.models.Emaid;
import com.shell.apitest.models.Product;
import com.shell.apitest.models.Status2Enum;
import com.shell.apitest.models.SubscriptionRenewalCadenceEnum;
import com.shell.apitest.models.TypeOfEmaidEnum;
import java.util.Arrays;

AccountDetails accountDetails = new AccountDetails.Builder(
    "account_id8",
    AccountStateEnum.PENDING,
    Arrays.asList(
        new Product.Builder(
            "ionna-premium",
            "IONNA Premium",
            "ChargingNetwork",
            DateTimeHelper.fromRfc8601DateTime("2026-01-01T00:00:00Z"),
            10D
        )
        .subscriptionValidUpto(DateTimeHelper.fromRfc8601DateTime("2026-12-31T00:00:00Z"))
        .subscriptionNextPayment(DateTimeHelper.fromRfc8601DateTime("2026-12-31T00:00:00Z"))
        .subscriptionFee(50D)
        .currency("USD")
        .subscriptionRenewalCadence(SubscriptionRenewalCadenceEnum.NO_RENEWAL)
        .build()
    ),
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.accountStateReason(AccountStateReasonEnum.PAYMENT_METHOD_CARD_EXPIRED)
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
.build();
```

