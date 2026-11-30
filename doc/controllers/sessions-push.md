# Sessions PUSH

```java
SessionsPUSHController sessionsPUSHController = client.getSessionsPUSHController();
```

## Class Name

`SessionsPUSHController`


# Receiver Put Session

Inform the eMSP's system about a new/updated Session object in the CPO's system.

When a PUT request is received for an existing Session object (the object is PUT to the
same URL), the newly received Session object SHALL replace the existing object.

Any charging_periods from the existing object SHALL be replaced by the charging_periods
from the newly received Session object. If the new Session object does not contain
charging_periods (field is omitted or contains an empty list), the charging_periods of
the existing object SHALL be removed (replaced by the new empty list).

```java
CompletableFuture<OCPIResponse> receiverPutSessionAsync(
    final String xRequestID,
    final String xCorrelationID,
    final String countryCode,
    final String partyId,
    final String sessionId,
    final Session body)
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
| `sessionId` | `String` | Template, Required | Session.id of the Session object to retrieve or update.<br><br>**Constraints**: *Maximum Length*: `36` |
| `body` | [`Session`](../../doc/models/session.md) | Body, Required | New or updated Session object. |

## Response Type

**200**: Successful OCPI response.

[`OCPIResponse`](../../doc/models/ocpi-response.md)

## Example Usage

```java
String xRequestID = "X-Request-ID2";
String xCorrelationID = "X-Correlation-ID2";
String countryCode = "country_code0";
String partyId = "party_id2";
String sessionId = "session_id8";
Session body = new Session.Builder(
    "country_code6",
    "party_id8",
    "id6",
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
    137.82D,
    new CdrToken.Builder(
        "country_code8",
        "party_id4",
        TokenTypeEnum.OTHER,
        "contract_id0"
    )
    .build(),
    AuthMethodEnum.WHITELIST,
    "location_id0",
    "evse_uid0",
    "currency6",
    SessionStatusEnum.RESERVATION,
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.build();

sessionsPUSHController.receiverPutSessionAsync(xRequestID, xCorrelationID, countryCode, partyId, sessionId, body).thenAccept(result -> {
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

