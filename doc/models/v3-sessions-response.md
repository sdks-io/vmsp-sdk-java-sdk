
# V3 Sessions Response

## Structure

`V3SessionsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. | int getStatusCode() | setStatusCode(int statusCode) |
| `StatusMessage` | `String` | Optional | An optional status message which may help when debugging. | String getStatusMessage() | setStatusMessage(String statusMessage) |
| `Timestamp` | `LocalDateTime` | Required | The time this message was generated. | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |
| `Data` | [`List<Session>`](../../doc/models/session.md) | Optional | Response data object or list of objects. | List<Session> getData() | setData(List<Session> data) |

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
import com.shell.apitest.models.V3SessionsResponse;
import java.util.Arrays;

V3SessionsResponse v3SessionsResponse = new V3SessionsResponse.Builder(
    1000,
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.statusMessage("status_message6")
.data(Arrays.asList(
        new Session.Builder(
            "country_code0",
            "party_id2",
            "id0",
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
            82.52D,
            new CdrToken.Builder(
                "country_code8",
                "party_id4",
                TokenTypeEnum.OTHER,
                "contract_id0"
            )
            .build(),
            AuthMethodEnum.WHITELIST,
            "location_id4",
            "evse_uid4",
            "currency0",
            SessionStatusEnum.IDLING,
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
        )
        .endDateTime(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
        .authorizationReference("authorization_reference0")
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
                    .build(),
                new AddOnFee.Builder()
                    .name(ChargeTypeEnum.TAX)
                    .description("description6")
                    .amount(251.98D)
                    .feeCharged(35.08D)
                    .type(AddOnFeeTypeEnum.HOURLY)
                    .build()
            ))
        .connectorId("connector_id6")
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
        .build(),
        new Session.Builder(
            "country_code0",
            "party_id2",
            "id0",
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
            82.52D,
            new CdrToken.Builder(
                "country_code8",
                "party_id4",
                TokenTypeEnum.OTHER,
                "contract_id0"
            )
            .build(),
            AuthMethodEnum.WHITELIST,
            "location_id4",
            "evse_uid4",
            "currency0",
            SessionStatusEnum.IDLING,
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
        )
        .endDateTime(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
        .authorizationReference("authorization_reference0")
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
                    .build(),
                new AddOnFee.Builder()
                    .name(ChargeTypeEnum.TAX)
                    .description("description6")
                    .amount(251.98D)
                    .feeCharged(35.08D)
                    .type(AddOnFeeTypeEnum.HOURLY)
                    .build()
            ))
        .connectorId("connector_id6")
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
        .build()
    ))
.build();
```

