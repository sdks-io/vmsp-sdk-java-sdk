
# Session

The Session object describes one charging session. That doesn't mean it is required that energy
has been transferred between EV and the Charge Point. It is possible that the EV never took
energy from the Charge Point because it was instructed not to take energy by the driver.
But as the EV was connected to the Charge Point, some form of start tariff, park tariff or
reservation cost might be relevant.

## Structure

`Session`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `CountryCode` | `String` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this Session.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` | String getCountryCode() | setCountryCode(String countryCode) |
| `PartyId` | `String` | Required | ID of the CPO that 'owns' this Session (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | String getPartyId() | setPartyId(String partyId) |
| `Id` | `String` | Required | The unique id that identifies the charging session in the CPO platform.<br><br>**Constraints**: *Maximum Length*: `36` | String getId() | setId(String id) |
| `StartDateTime` | `LocalDateTime` | Required | The timestamp when the session became ACTIVE in the Charge Point.<br>When the session is still PENDING, this field SHALL be set to the time the Session was<br>created at the Charge Point. When a Session goes from PENDING to ACTIVE, this field SHALL<br>be updated to the moment the Session went to ACTIVE in the Charge Point. | LocalDateTime getStartDateTime() | setStartDateTime(LocalDateTime startDateTime) |
| `EndDateTime` | `LocalDateTime` | Optional | The timestamp when the session was completed/finished, charging might have finished before the session ends, for example EV is full, but parking cost also has to be paid. | LocalDateTime getEndDateTime() | setEndDateTime(LocalDateTime endDateTime) |
| `Kwh` | `double` | Required | How many kWh were charged. | double getKwh() | setKwh(double kwh) |
| `CdrToken` | [`CdrToken`](../../doc/models/cdr-token.md) | Required | Token information used to start a charging session, containing all relevant information to identify the unique token. | CdrToken getCdrToken() | setCdrToken(CdrToken cdrToken) |
| `AuthMethod` | [`AuthMethodEnum`](../../doc/models/auth-method-enum.md) | Required | Method used for authentication. | AuthMethodEnum getAuthMethod() | setAuthMethod(AuthMethodEnum authMethod) |
| `AuthorizationReference` | `String` | Optional | Reference to the authorization given by the eMSP. When the eMSP provided an<br>authorization_reference in either real-time authorization, StartSession or ReserveNow,<br>this field SHALL contain the same value. When different authorization_reference values<br>have been given by the eMSP that are relevant to this Session, the last given value<br>SHALL be used here.<br><br>**Constraints**: *Maximum Length*: `36` | String getAuthorizationReference() | setAuthorizationReference(String authorizationReference) |
| `AddOnFee` | [`List<AddOnFee>`](../../doc/models/add-on-fee.md) | Optional | - | List<AddOnFee> getAddOnFee() | setAddOnFee(List<AddOnFee> addOnFee) |
| `LocationId` | `String` | Required | Location.id of the Location object of this CPO, on which the charging session is/was happening.<br><br>**Constraints**: *Maximum Length*: `64` | String getLocationId() | setLocationId(String locationId) |
| `EvseUid` | `String` | Required | EVSE.uid of the EVSE of this Location on which the charging session is/was happening. Allowed to be set to '#NA' when this session is created for a reservation, but no EVSE yet assigned to the driver.<br><br>**Constraints**: *Maximum Length*: `36` | String getEvseUid() | setEvseUid(String evseUid) |
| `ConnectorId` | `String` | Optional | Connector.id of the Connector of this Location where the charging session is/was happening. Allowed to be set to '#NA' when this session is created for a reservation, but no connector yet assigned to the driver.<br><br>**Constraints**: *Maximum Length*: `36` | String getConnectorId() | setConnectorId(String connectorId) |
| `Currency` | `String` | Required | ISO 4217 code of the currency used for this session.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | String getCurrency() | setCurrency(String currency) |
| `ChargingPeriods` | [`List<ChargingPeriod>`](../../doc/models/charging-period.md) | Optional | An optional list of Charging Periods that can be used to calculate and verify the total cost. | List<ChargingPeriod> getChargingPeriods() | setChargingPeriods(List<ChargingPeriod> chargingPeriods) |
| `TotalCost` | [`Price`](../../doc/models/price.md) | Optional | Price information with tax details. | Price getTotalCost() | setTotalCost(Price totalCost) |
| `Status` | [`SessionStatusEnum`](../../doc/models/session-status-enum.md) | Required | Defines the state of a session. | SessionStatusEnum getStatus() | setStatus(SessionStatusEnum status) |
| `LastUpdated` | `LocalDateTime` | Required | Timestamp when this Session was last updated (or created). | LocalDateTime getLastUpdated() | setLastUpdated(LocalDateTime lastUpdated) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.AddOnFee;
import com.shell.apitest.models.AddOnFeeTypeEnum;
import com.shell.apitest.models.AuthMethodEnum;
import com.shell.apitest.models.CdrDimension;
import com.shell.apitest.models.CdrDimensionTypeEnum;
import com.shell.apitest.models.CdrToken;
import com.shell.apitest.models.ChargeTypeEnum;
import com.shell.apitest.models.ChargingPeriod;
import com.shell.apitest.models.Session;
import com.shell.apitest.models.SessionStatusEnum;
import com.shell.apitest.models.TokenTypeEnum;
import java.util.Arrays;

Session session = new Session.Builder(
    "country_code8",
    "party_id0",
    "id8",
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
    59.2D,
    new CdrToken.Builder(
        "country_code8",
        "party_id4",
        TokenTypeEnum.OTHER,
        "contract_id0"
    )
    .build(),
    AuthMethodEnum.COMMAND,
    "location_id2",
    "evse_uid8",
    "currency8",
    SessionStatusEnum.IDLING,
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.endDateTime(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
.authorizationReference("authorization_reference8")
.addOnFee(Arrays.asList(
        new AddOnFee.Builder()
            .name(ChargeTypeEnum.TAX)
            .description("description6")
            .amount(251.98D)
            .feeCharged(35.08D)
            .type(AddOnFeeTypeEnum.HOURLY)
            .build(),
        new AddOnFee.Builder()
            .name(ChargeTypeEnum.TAX)
            .description("description6")
            .amount(251.98D)
            .feeCharged(35.08D)
            .type(AddOnFeeTypeEnum.HOURLY)
            .build()
    ))
.connectorId("connector_id4")
.chargingPeriods(Arrays.asList(
        new ChargingPeriod.Builder(
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
            Arrays.asList(
                new CdrDimension.Builder(
                    CdrDimensionTypeEnum.MAX_POWER,
                    148.9D
                )
                .build(),
                new CdrDimension.Builder(
                    CdrDimensionTypeEnum.MAX_POWER,
                    148.9D
                )
                .build()
            )
        )
        .tariffId("tariff_id2")
        .build(),
        new ChargingPeriod.Builder(
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
            Arrays.asList(
                new CdrDimension.Builder(
                    CdrDimensionTypeEnum.MAX_POWER,
                    148.9D
                )
                .build(),
                new CdrDimension.Builder(
                    CdrDimensionTypeEnum.MAX_POWER,
                    148.9D
                )
                .build()
            )
        )
        .tariffId("tariff_id2")
        .build()
    ))
.build();
```

