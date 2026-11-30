# CD Rs PUSH

```java
CDRsPUSHController cDRsPUSHController = client.getCDRsPUSHController();
```

## Class Name

`CDRsPUSHController`


# Receiver Post Cdr

Creates a new CDR. The POST method should contain the full and final CDR object.
CDRs cannot be changed or replaced once sent. Instead, a Credit CDR can be sent. Even though CDRs cannot change, it is possible that CDRs are delivered more than once.

```java
CompletableFuture<OCPIResponse> receiverPostCdrAsync(
    final String xRequestID,
    final String xCorrelationID,
    final CDR body)
```

## Authentication

This endpoint requires [ocpiAuthorization](../../doc/auth/custom-header-signature.md) **OR** [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `String` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `String` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `body` | [`CDR`](../../doc/models/cdr.md) | Body, Required | The new CDR object. |

## Response Type

**201**: CDR successfully created. The Location header contains the URL to the newly created CDR.

[`OCPIResponse`](../../doc/models/ocpi-response.md)

## Example Usage

```java
String xRequestID = "X-Request-ID2";
String xCorrelationID = "X-Correlation-ID2";
CDR body = new CDR.Builder(
    "country_code6",
    "party_id8",
    "id6",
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
    .build(),
    "currency6",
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
        .build()
    ),
    new Price.Builder(
        40.94D
    )
    .build(),
    208.56D,
    184.48D,
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.build();

cDRsPUSHController.receiverPostCdrAsync(xRequestID, xCorrelationID, body).thenAccept(result -> {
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

