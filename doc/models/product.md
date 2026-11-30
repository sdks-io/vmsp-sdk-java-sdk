
# Product

List of subscription products associated with the user account.

## Structure

`Product`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ServiceProductId` | `String` | Required | Unique identifier for the service product. | String getServiceProductId() | setServiceProductId(String serviceProductId) |
| `ServiceName` | `String` | Required | Name of the service. | String getServiceName() | setServiceName(String serviceName) |
| `ServiceProviderName` | `String` | Required | Name of the service provider. | String getServiceProviderName() | setServiceProviderName(String serviceProviderName) |
| `SubscribedOn` | `LocalDateTime` | Required | Timestamp when the service was subscribed to. | LocalDateTime getSubscribedOn() | setSubscribedOn(LocalDateTime subscribedOn) |
| `SubscriptionValidUpto` | `LocalDateTime` | Optional | Date until which the subscription is valid. | LocalDateTime getSubscriptionValidUpto() | setSubscriptionValidUpto(LocalDateTime subscriptionValidUpto) |
| `SubscriptionNextPayment` | `LocalDateTime` | Optional | Date of the next payment. | LocalDateTime getSubscriptionNextPayment() | setSubscriptionNextPayment(LocalDateTime subscriptionNextPayment) |
| `SubscriptionFee` | `Double` | Optional | Subscription fee amount. | Double getSubscriptionFee() | setSubscriptionFee(Double subscriptionFee) |
| `Currency` | `String` | Optional | Currency code (ISO 4217). | String getCurrency() | setCurrency(String currency) |
| `SubscriptionRenewalCadence` | [`SubscriptionRenewalCadenceEnum`](../../doc/models/subscription-renewal-cadence-enum.md) | Optional | Subscription renewal frequency. | SubscriptionRenewalCadenceEnum getSubscriptionRenewalCadence() | setSubscriptionRenewalCadence(SubscriptionRenewalCadenceEnum subscriptionRenewalCadence) |
| `Discount` | `double` | Required | Discount value associated with the product. | double getDiscount() | setDiscount(double discount) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.Product;
import com.shell.apitest.models.SubscriptionRenewalCadenceEnum;

Product product = new Product.Builder(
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
.build();
```

