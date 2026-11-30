
# Tariff

A Tariff object consists of a list of one or more Tariff Elements, which in turn consist of
Price Components. A Tariff Element is a group of Price Components that apply under the same
conditions. The rules for the conditions under which a Tariff Element applies are known as
its "restrictions". A Price Component describes how the usage of a particular dimension
(time, energy, etcetera) is mapped to an amount of money owed.

When the list of Tariff Elements contains more than one Element that has a Price Component
for a certain dimension, then the first Tariff Element with a Price Component for that
dimension in the list with matching Tariff Restrictions will be used.

To define a "Free of Charge" tariff in OCPI, a Tariff containing one Tariff Element with
no restrictions containing one Price Component with type = FLAT and price = 0.00 has to
be provided.

## Structure

`Tariff`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CountryCode` | `String` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this Tariff.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` | String getCountryCode() | setCountryCode(String countryCode) |
| `PartyId` | `String` | Required | ID of the CPO that 'owns' this Tariff (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | String getPartyId() | setPartyId(String partyId) |
| `Id` | `String` | Required | Uniquely identifies the tariff within the CPO's platform (and suboperator platforms).<br><br>**Constraints**: *Maximum Length*: `64` | String getId() | setId(String id) |
| `Currency` | `String` | Required | ISO-4217 code of the currency of this tariff.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | String getCurrency() | setCurrency(String currency) |
| `Type` | [`TariffTypeEnum`](../../doc/models/tariff-type-enum.md) | Optional | Type of tariff. | TariffTypeEnum getType() | setType(TariffTypeEnum type) |
| `TariffAltText` | [`List<DisplayText>`](../../doc/models/display-text.md) | Optional | List of multi-language alternative tariff info texts. | List<DisplayText> getTariffAltText() | setTariffAltText(List<DisplayText> tariffAltText) |
| `TariffAltUrl` | `String` | Optional | URL to a web page that contains an explanation of the tariff information in human readable form. | String getTariffAltUrl() | setTariffAltUrl(String tariffAltUrl) |
| `MinPrice` | [`PriceLimit`](../../doc/models/price-limit.md) | Optional | Price limit with before and after taxes values. | PriceLimit getMinPrice() | setMinPrice(PriceLimit minPrice) |
| `MaxPrice` | [`PriceLimit`](../../doc/models/price-limit.md) | Optional | Price limit with before and after taxes values. | PriceLimit getMaxPrice() | setMaxPrice(PriceLimit maxPrice) |
| `PreauthorizeAmount` | `Double` | Optional | The amount that a Payment Terminal Provider should preauthorize when handling card<br>payment for a Session with this Tariff. | Double getPreauthorizeAmount() | setPreauthorizeAmount(Double preauthorizeAmount) |
| `TaxIncluded` | [`TaxIncludedEnum`](../../doc/models/tax-included-enum.md) | Required | Indicates whether tax is included in the tariff price components. | TaxIncludedEnum getTaxIncluded() | setTaxIncluded(TaxIncludedEnum taxIncluded) |
| `Elements` | [`List<TariffElement>`](../../doc/models/tariff-element.md) | Required | List of Tariff Elements.<br><br>**Constraints**: *Minimum Items*: `1` | List<TariffElement> getElements() | setElements(List<TariffElement> elements) |
| `StartDateTime` | `LocalDateTime` | Optional | The time when this tariff becomes active, in UTC. time_zone field of the Location can<br>be used to convert to local time. Typically used for a new tariff that is already given<br>with the location, before it becomes active. | LocalDateTime getStartDateTime() | setStartDateTime(LocalDateTime startDateTime) |
| `EndDateTime` | `LocalDateTime` | Optional | The time after which this tariff is no longer valid, in UTC. time_zone field of the<br>Location can be used to convert to local time. Typically used when this tariff is going<br>to be replaced with a different tariff in the near future. | LocalDateTime getEndDateTime() | setEndDateTime(LocalDateTime endDateTime) |
| `EnergyMix` | [`EnergyMix`](../../doc/models/energy-mix.md) | Optional | This type is used to specify the energy mix and environmental impact of the supplied energy at a location or in a tariff. | EnergyMix getEnergyMix() | setEnergyMix(EnergyMix energyMix) |
| `LastUpdated` | `LocalDateTime` | Required | Timestamp when this Tariff was last updated (or created). | LocalDateTime getLastUpdated() | setLastUpdated(LocalDateTime lastUpdated) |
| `ShellServiceProductId` | `String` | Optional | Unique identifier for the service, which has a one-to-one relationship with the corresponding product identifier (shell_service_product_ID).<br><br>**Constraints**: *Maximum Length*: `100` | String getShellServiceProductId() | setShellServiceProductId(String shellServiceProductId) |
| `ShellServiceProviderName` | `String` | Optional | Name of the service provider, which has a one-to-one relationship with the corresponding product name (shell_service_provider_name).<br><br>**Constraints**: *Maximum Length*: `100` | String getShellServiceProviderName() | setShellServiceProviderName(String shellServiceProviderName) |
| `ShellServiceName` | `String` | Optional | Name of the charging service, which has a one-to-one relationship with the corresponding product name (shell_service_name).<br><br>**Constraints**: *Maximum Length*: `100` | String getShellServiceName() | setShellServiceName(String shellServiceName) |
| `LegacyType` | [`TariffTypeEnum`](../../doc/models/tariff-type-enum.md) | Optional | Type of tariff. | TariffTypeEnum getLegacyType() | setLegacyType(TariffTypeEnum legacyType) |
| `AddOnFee` | [`List<AddOnFee>`](../../doc/models/add-on-fee.md) | Optional | - | List<AddOnFee> getAddOnFee() | setAddOnFee(List<AddOnFee> addOnFee) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.DisplayText;
import com.shell.apitest.models.PriceComponent;
import com.shell.apitest.models.PriceLimit;
import com.shell.apitest.models.Tariff;
import com.shell.apitest.models.TariffDimensionTypeEnum;
import com.shell.apitest.models.TariffElement;
import com.shell.apitest.models.TariffRestrictions;
import com.shell.apitest.models.TariffTypeEnum;
import com.shell.apitest.models.TaxIncludedEnum;
import java.util.Arrays;

Tariff tariff = new Tariff.Builder(
    "country_code6",
    "party_id8",
    "id6",
    "currency6",
    TaxIncludedEnum.YES,
    Arrays.asList(
        new TariffElement.Builder(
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
        .build()
    ),
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.type(TariffTypeEnum.PROFILE_CHEAP)
.tariffAltText(Arrays.asList(
        new DisplayText.Builder(
            "language6",
            "text4"
        )
        .build(),
        new DisplayText.Builder(
            "language6",
            "text4"
        )
        .build(),
        new DisplayText.Builder(
            "language6",
            "text4"
        )
        .build()
    ))
.tariffAltUrl("tariff_alt_url2")
.minPrice(new PriceLimit.Builder(
        101.04D
    )
    .afterTaxes(247.66D)
    .build())
.maxPrice(new PriceLimit.Builder(
        63.46D
    )
    .afterTaxes(210.08D)
    .build())
.shellServiceProductId("ionna-premium")
.shellServiceProviderName("ChargingNetwork")
.shellServiceName("IONNA Premium")
.build();
```

