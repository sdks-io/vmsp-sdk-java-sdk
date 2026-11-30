# Tariffs PUSH

```java
TariffsPUSHController tariffsPUSHController = client.getTariffsPUSHController();
```

## Class Name

`TariffsPUSHController`


# Receiver Put Tariff

Push new or updated Tariff object to the eMSP.

```java
CompletableFuture<OCPIResponse> receiverPutTariffAsync(
    final String xRequestID,
    final String xCorrelationID,
    final String countryCode,
    final String partyId,
    final String tariffId,
    final Tariff body)
```

## Authentication

This endpoint requires [ocpiAuthorization](../../doc/auth/custom-header-signature.md) **OR** [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `String` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `String` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `countryCode` | `String` | Template, Required | Country code of the CPO that 'owns' this object (ISO-3166 alpha-2).<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `partyId` | `String` | Template, Required | Party ID (Provider ID) of the CPO that 'owns' this object (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `tariffId` | `String` | Template, Required | Tariff.id of the Tariff object to retrieve, update, or delete.<br><br>**Constraints**: *Maximum Length*: `64` |
| `body` | [`Tariff`](../../doc/models/tariff.md) | Body, Required | New or updated Tariff object. |

## Response Type

**200**: Successful OCPI response.

[`OCPIResponse`](../../doc/models/ocpi-response.md)

## Example Usage

```java
String xRequestID = "X-Request-ID2";
String xCorrelationID = "X-Correlation-ID2";
String countryCode = "country_code0";
String partyId = "party_id2";
String tariffId = "tariff_id0";
Tariff body = new Tariff.Builder(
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
                .build()
            )
        )
        .build()
    ),
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.shellServiceProductId("ionna-premium")
.shellServiceProviderName("ChargingNetwork")
.shellServiceName("IONNA Premium")
.build();

tariffsPUSHController.receiverPutTariffAsync(xRequestID, xCorrelationID, countryCode, partyId, tariffId, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof OCPIErrorResponseException) {
        OCPIErrorResponseException oCPIErrorResponseException = (OCPIErrorResponseException) cause;
        oCPIErrorResponseException.printStackTrace();
    } else if (cause instanceof OCPIUnauthorizedResponseException) {
        OCPIUnauthorizedResponseException oCPIUnauthorizedResponseException = (OCPIUnauthorizedResponseException) cause;
        oCPIUnauthorizedResponseException.printStackTrace();
    } else {
        // fallback for unexpected errors
        exception.printStackTrace();
    }

    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | OCPI error response envelope | [`OCPIErrorResponseException`](../../doc/models/ocpi-error-response-exception.md) |
| 401 | Authorization failed. The credentials token is missing, invalid, or does not<br>match any known party. | [`OCPIUnauthorizedResponseException`](../../doc/models/ocpi-unauthorized-response-exception.md) |

