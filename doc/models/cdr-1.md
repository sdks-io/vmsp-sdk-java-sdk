
# CDR 1

Response data object or list of objects.

## Structure

`CDR1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CountryCode` | `String` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this CDR.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` | String getCountryCode() | setCountryCode(String countryCode) |
| `PartyId` | `String` | Required | ID of the CPO that 'owns' this CDR (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | String getPartyId() | setPartyId(String partyId) |
| `Id` | `String` | Required | Uniquely identifies the CDR.<br><br>**Constraints**: *Maximum Length*: `64` | String getId() | setId(String id) |
| `StartDateTime` | `LocalDateTime` | Required | Start timestamp of the charging session, or in-case of a reservation (before the start of a session) the start of the reservation. | LocalDateTime getStartDateTime() | setStartDateTime(LocalDateTime startDateTime) |
| `EndDateTime` | `LocalDateTime` | Required | The timestamp when the session was completed/finished, charging might have finished before the session ends, for example EV is full, but parking cost also has to be paid. | LocalDateTime getEndDateTime() | setEndDateTime(LocalDateTime endDateTime) |
| `SessionId` | `String` | Optional | Unique ID of the Session for which this CDR is sent. Is only allowed to be omitted when the CPO has not implemented the Sessions module or this CDR is the result of a reservation that never became a charging session.<br><br>**Constraints**: *Maximum Length*: `36` | String getSessionId() | setSessionId(String sessionId) |
| `BookingId` | `String` | Optional | Unique ID of the Booking for which this CDR can also be sent. Is only allowed to be omitted when the Session was reserved.<br><br>**Constraints**: *Maximum Length*: `36` | String getBookingId() | setBookingId(String bookingId) |
| `CdrToken` | [`CdrToken`](../../doc/models/cdr-token.md) | Required | Token information used to start a charging session, containing all relevant information to identify the unique token. | CdrToken getCdrToken() | setCdrToken(CdrToken cdrToken) |
| `AuthMethod` | [`AuthMethodEnum`](../../doc/models/auth-method-enum.md) | Required | Method used for authentication. | AuthMethodEnum getAuthMethod() | setAuthMethod(AuthMethodEnum authMethod) |
| `AuthorizationReference` | `String` | Optional | Reference to the authorization given by the eMSP. When the eMSP provided an<br>authorization_reference in either real-time authorization, StartSession or ReserveNow,<br>this field SHALL contain the same value. When different authorization_reference values<br>have been given by the eMSP that are relevant to this Session, the last given value<br>SHALL be used here.<br><br>**Constraints**: *Maximum Length*: `36` | String getAuthorizationReference() | setAuthorizationReference(String authorizationReference) |
| `CdrLocation` | [`CdrLocation`](../../doc/models/cdr-location.md) | Required | The CdrLocation class contains only the relevant information from the Location object<br>that is needed in a CDR. | CdrLocation getCdrLocation() | setCdrLocation(CdrLocation cdrLocation) |
| `MeterId` | `String` | Optional | Identification of the Meter inside the Charge Point.<br><br>**Constraints**: *Maximum Length*: `255` | String getMeterId() | setMeterId(String meterId) |
| `Currency` | `String` | Required | Currency of the CDR in ISO 4217 Code.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | String getCurrency() | setCurrency(String currency) |
| `Tariffs` | [`List<Tariff>`](../../doc/models/tariff.md) | Optional | List of relevant Tariffs, see the Tariffs module. When relevant, a "Free of Charge"<br>tariff should also be in this list, and point to a defined "Free of Charge" Tariff. | List<Tariff> getTariffs() | setTariffs(List<Tariff> tariffs) |
| `ChargingPeriods` | [`List<ChargingPeriod>`](../../doc/models/charging-period.md) | Required | List of Charging Periods that make up this charging session.<br><br>**Constraints**: *Minimum Items*: `1` | List<ChargingPeriod> getChargingPeriods() | setChargingPeriods(List<ChargingPeriod> chargingPeriods) |
| `SignedData` | [`SignedData`](../../doc/models/signed-data.md) | Optional | This class contains all the information of the signed data. Which encoding method is used,<br>if needed, the public key and a list of signed values. | SignedData getSignedData() | setSignedData(SignedData signedData) |
| `TotalCost` | [`Price`](../../doc/models/price.md) | Required | Price information with tax details. | Price getTotalCost() | setTotalCost(Price totalCost) |
| `TotalFixedCost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. | Price getTotalFixedCost() | setTotalFixedCost(Price totalFixedCost) |
| `TotalEnergy` | `double` | Required | Total energy charged, in kWh. | double getTotalEnergy() | setTotalEnergy(double totalEnergy) |
| `TotalEnergyCost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. | Price getTotalEnergyCost() | setTotalEnergyCost(Price totalEnergyCost) |
| `TotalTime` | `double` | Required | Total duration of the charging session (including the duration of charging and not charging), in hours. | double getTotalTime() | setTotalTime(double totalTime) |
| `TotalTimeCost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. | Price getTotalTimeCost() | setTotalTimeCost(Price totalTimeCost) |
| `TotalParkingTime` | `Double` | Optional | Total duration of the charging session where the EV was not charging (no energy was transferred between EVSE and EV), in hours. | Double getTotalParkingTime() | setTotalParkingTime(Double totalParkingTime) |
| `TotalParkingCost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. | Price getTotalParkingCost() | setTotalParkingCost(Price totalParkingCost) |
| `TotalReservationCost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. | Price getTotalReservationCost() | setTotalReservationCost(Price totalReservationCost) |
| `Remark` | `String` | Optional | Optional remark, can be used to provide additional human readable information to the CDR, for example reason why a transaction was stopped.<br><br>**Constraints**: *Maximum Length*: `255` | String getRemark() | setRemark(String remark) |
| `AddOnFee` | [`List<AddOnFee>`](../../doc/models/add-on-fee.md) | Optional | - | List<AddOnFee> getAddOnFee() | setAddOnFee(List<AddOnFee> addOnFee) |
| `InvoiceReferenceId` | `String` | Optional | This field can be used to reference an invoice, that will later be sent for this CDR. Making it easier to link a CDR to a given invoice. Maybe even group CDRs that will be on the same invoice.<br><br>**Constraints**: *Maximum Length*: `39` | String getInvoiceReferenceId() | setInvoiceReferenceId(String invoiceReferenceId) |
| `Credit` | `Boolean` | Optional | When set to true, this is a Credit CDR, and the field credit_reference_id needs to be set as well. | Boolean getCredit() | setCredit(Boolean credit) |
| `CreditReferenceId` | `String` | Optional | Is required to be set for a Credit CDR. This SHALL contain the id of the CDR for which this is a Credit CDR.<br><br>**Constraints**: *Maximum Length*: `39` | String getCreditReferenceId() | setCreditReferenceId(String creditReferenceId) |
| `HomeChargingCompensation` | `Boolean` | Optional | When set to true, this CDR is for a charging session using the home charger of the EV Driver for which the energy cost needs to be financially compensated to the EV Driver. | Boolean getHomeChargingCompensation() | setHomeChargingCompensation(Boolean homeChargingCompensation) |
| `LastUpdated` | `LocalDateTime` | Required | Timestamp when this CDR was last updated (or created). | LocalDateTime getLastUpdated() | setLastUpdated(LocalDateTime lastUpdated) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.AuthMethodEnum;
import com.shell.apitest.models.CDR1;
import com.shell.apitest.models.CdrDimension;
import com.shell.apitest.models.CdrDimensionTypeEnum;
import com.shell.apitest.models.CdrLocation;
import com.shell.apitest.models.CdrToken;
import com.shell.apitest.models.ChargingPeriod;
import com.shell.apitest.models.ConnectorFormatEnum;
import com.shell.apitest.models.ConnectorTypeEnum;
import com.shell.apitest.models.DisplayText;
import com.shell.apitest.models.GeoLocation;
import com.shell.apitest.models.PowerTypeEnum;
import com.shell.apitest.models.Price;
import com.shell.apitest.models.PriceComponent;
import com.shell.apitest.models.PriceLimit;
import com.shell.apitest.models.Tariff;
import com.shell.apitest.models.TariffDimensionTypeEnum;
import com.shell.apitest.models.TariffElement;
import com.shell.apitest.models.TariffRestrictions;
import com.shell.apitest.models.TariffTypeEnum;
import com.shell.apitest.models.TaxAmount;
import com.shell.apitest.models.TaxIncludedEnum;
import com.shell.apitest.models.TokenTypeEnum;
import java.util.Arrays;

CDR1 cDR1 = new CDR1.Builder(
    "country_code8",
    "party_id0",
    "id8",
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
    new CdrToken.Builder(
        "country_code8",
        "party_id4",
        TokenTypeEnum.OTHER,
        "contract_id0"
    )
    .build(),
    AuthMethodEnum.WHITELIST,
    new CdrLocation.Builder(
        "id4",
        "address0",
        "city4",
        "country8",
        new GeoLocation.Builder(
            "50.770774",
            "-126.104965"
        )
        .build(),
        "evse_uid2",
        "evse_id6",
        "connector_id0",
        ConnectorTypeEnum.DOMESTIC_E,
        ConnectorFormatEnum.SOCKET,
        PowerTypeEnum.AC_1_PHASE
    )
    .name("name4")
    .postalCode("postal_code6")
    .state("state0")
    .build(),
    "currency8",
    Arrays.asList(
        new ChargingPeriod.Builder(
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
            Arrays.asList(
                new CdrDimension.Builder(
                    CdrDimensionTypeEnum.MAX_POWER,
                    148.9D
                )
                .build()
            )
        )
        .tariffId("tariff_id2")
        .build()
    ),
    new Price.Builder(
        40.94D
    )
    .taxes(Arrays.asList(
            new TaxAmount.Builder(
                "name0",
                37.12D
            )
            .accountNumber("account_number0")
            .percentage(98.08D)
            .build()
        ))
    .build(),
    78.68D,
    54.6D,
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.sessionId("session_id0")
.bookingId("booking_id2")
.authorizationReference("authorization_reference8")
.meterId("meter_id0")
.tariffs(Arrays.asList(
        new Tariff.Builder(
            "country_code8",
            "party_id0",
            "id8",
            "currency8",
            TaxIncludedEnum.NO,
            Arrays.asList(
                new TariffElement.Builder(
                    Arrays.asList(
                        new PriceComponent.Builder(
                            TariffDimensionTypeEnum.CONGESTION_TIME,
                            107.9D,
                            52
                        )
                        .vat(186.46D)
                        .build(),
                        new PriceComponent.Builder(
                            TariffDimensionTypeEnum.CONGESTION_TIME,
                            107.9D,
                            52
                        )
                        .vat(186.46D)
                        .build(),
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
        .type(TariffTypeEnum.PROFILE_FAST)
        .tariffAltText(Arrays.asList(
                new DisplayText.Builder(
                    "language6",
                    "text4"
                )
                .build()
            ))
        .tariffAltUrl("tariff_alt_url4")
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
        .build(),
        new Tariff.Builder(
            "country_code8",
            "party_id0",
            "id8",
            "currency8",
            TaxIncludedEnum.NO,
            Arrays.asList(
                new TariffElement.Builder(
                    Arrays.asList(
                        new PriceComponent.Builder(
                            TariffDimensionTypeEnum.CONGESTION_TIME,
                            107.9D,
                            52
                        )
                        .vat(186.46D)
                        .build(),
                        new PriceComponent.Builder(
                            TariffDimensionTypeEnum.CONGESTION_TIME,
                            107.9D,
                            52
                        )
                        .vat(186.46D)
                        .build(),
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
        .type(TariffTypeEnum.PROFILE_FAST)
        .tariffAltText(Arrays.asList(
                new DisplayText.Builder(
                    "language6",
                    "text4"
                )
                .build()
            ))
        .tariffAltUrl("tariff_alt_url4")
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
        .build(),
        new Tariff.Builder(
            "country_code8",
            "party_id0",
            "id8",
            "currency8",
            TaxIncludedEnum.NO,
            Arrays.asList(
                new TariffElement.Builder(
                    Arrays.asList(
                        new PriceComponent.Builder(
                            TariffDimensionTypeEnum.CONGESTION_TIME,
                            107.9D,
                            52
                        )
                        .vat(186.46D)
                        .build(),
                        new PriceComponent.Builder(
                            TariffDimensionTypeEnum.CONGESTION_TIME,
                            107.9D,
                            52
                        )
                        .vat(186.46D)
                        .build(),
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
        .type(TariffTypeEnum.PROFILE_FAST)
        .tariffAltText(Arrays.asList(
                new DisplayText.Builder(
                    "language6",
                    "text4"
                )
                .build()
            ))
        .tariffAltUrl("tariff_alt_url4")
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
        .build()
    ))
.build();
```

