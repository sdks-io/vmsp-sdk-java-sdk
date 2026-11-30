
# V3 Tariffs Response

## Structure

`V3TariffsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. | int getStatusCode() | setStatusCode(int statusCode) |
| `StatusMessage` | `String` | Optional | An optional status message which may help when debugging. | String getStatusMessage() | setStatusMessage(String statusMessage) |
| `Timestamp` | `LocalDateTime` | Required | The time this message was generated. | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |
| `Data` | [`List<Tariff>`](../../doc/models/tariff.md) | Optional | Response data object or list of objects. | List<Tariff> getData() | setData(List<Tariff> data) |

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
import com.shell.apitest.models.V3TariffsResponse;
import java.util.Arrays;

V3TariffsResponse v3TariffsResponse = new V3TariffsResponse.Builder(
    1000,
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.statusMessage("status_message8")
.data(Arrays.asList(
        new Tariff.Builder(
            "country_code0",
            "party_id2",
            "id0",
            "currency0",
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
                .build(),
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
                .build(),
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
        .type(TariffTypeEnum.AD_HOC_PAYMENT)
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
        .tariffAltUrl("tariff_alt_url6")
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
            "country_code0",
            "party_id2",
            "id0",
            "currency0",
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
                .build(),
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
                .build(),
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
        .type(TariffTypeEnum.AD_HOC_PAYMENT)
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
        .tariffAltUrl("tariff_alt_url6")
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
            "country_code0",
            "party_id2",
            "id0",
            "currency0",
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
                .build(),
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
                .build(),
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
        .type(TariffTypeEnum.AD_HOC_PAYMENT)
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
        .tariffAltUrl("tariff_alt_url6")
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

