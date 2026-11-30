
# V3 Cdrs Response

## Structure

`V3CdrsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. | int getStatusCode() | setStatusCode(int statusCode) |
| `StatusMessage` | `String` | Optional | An optional status message which may help when debugging. | String getStatusMessage() | setStatusMessage(String statusMessage) |
| `Timestamp` | `LocalDateTime` | Required | The time this message was generated. | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |
| `Data` | [`List<CDR>`](../../doc/models/cdr.md) | Optional | Response data object or list of objects. | List<CDR> getData() | setData(List<CDR> data) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.AuthMethodEnum;
import com.shell.apitest.models.CDR;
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
import com.shell.apitest.models.V3CdrsResponse;
import java.util.Arrays;

V3CdrsResponse v3CdrsResponse = new V3CdrsResponse.Builder(
    1000,
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.statusMessage("status_message0")
.data(Arrays.asList(
        new CDR.Builder(
            "country_code0",
            "party_id2",
            "id0",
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
                    "latitude4",
                    "longitude4"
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
            "currency0",
            Arrays.asList(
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
            172.9D,
            148.82D,
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
        )
        .sessionId("session_id2")
        .bookingId("booking_id4")
        .authorizationReference("authorization_reference0")
        .meterId("meter_id2")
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
        .build()
    ))
.build();
```

