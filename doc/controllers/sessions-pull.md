# Sessions PULL

```java
SessionsPULLController sessionsPULLController = client.getSessionsPULLController();
```

## Class Name

`SessionsPULLController`


# Sender Get Sessions

Fetch a list of Sessions from the CPO system (paginated).
Only Sessions with last_updated between the given date_from (including) and date_to (excluding) will be returned.
`date_from` is required unless at least one `session_id` is provided.

```java
CompletableFuture<V3SessionsResponse> senderGetSessionsAsync(
    final String xRequestID,
    final String xCorrelationID,
    final String oCPIToCountryCode,
    final String oCPIToPartyId,
    final LocalDateTime dateFrom,
    final LocalDateTime dateTo,
    final List<String> sessionId,
    final String locationId,
    final Integer offset,
    final Integer limit)
```

## Authentication

This endpoint requires [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `String` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `String` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `oCPIToCountryCode` | `String` | Header, Optional | When `location_id` is specified, this header can be used to identify the right CPO that owns the location. 'country code' of the CPO that owns this location. This must match the `country_code` field of the location. When it is not provided, the country code is "US".<br><br>**Default**: `"US"`<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` |
| `oCPIToPartyId` | `String` | Header, Optional | When `location_id` is specified, this header can be used to identify the right CPO that owns the location. 'party id' of the CPO that owns this location. This must match the `party_id` field of the entity.<br>When no party ID is provided and the `location_id` starts with three alphanumeric characters followed by an underscore (e.g., "TSL_1234" or "A1B_1234"), those first three characters are used as the party ID ("TSL" or "A1B"). Otherwise (e.g., "HBA1234"), the default party ID "GRL" is used.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` |
| `dateFrom` | `LocalDateTime` | Query, Optional | Only return Sessions that have last_updated after or equal to this Date/Time (inclusive). Required unless at least one session_id is provided. |
| `dateTo` | `LocalDateTime` | Query, Optional | Only return objects that have last_updated up to this Date/Time, but not including (exclusive). |
| `sessionId` | `List<String>` | Query, Optional | Filter sessions by one or more Session IDs. This parameter may be repeated to request multiple sessions, e.g. `/v3/sessions?session_id=1&session_id=2`. When the session is not found, the `session_id` is ignored and not returned in the response. When no session is found, an empty list will be returned.<br><br>**Constraints**: *Maximum Length*: `36` |
| `locationId` | `String` | Query, Optional | Filter sessions by Location ID. Only sessions that took place at the given location will be returned.<br><br>**Constraints**: *Maximum Length*: `64` |
| `offset` | `Integer` | Query, Optional | The offset of the first object returned. Default is 0.<br><br>**Default**: `0`<br><br>**Constraints**: `>= 0` |
| `limit` | `Integer` | Query, Optional | Maximum number of objects to GET.<br><br>**Constraints**: `>= 1` |

## Response Type

**200**: Successful response containing a list of Session objects.

[`V3SessionsResponse`](../../doc/models/v3-sessions-response.md)

## Example Usage

```java
String xRequestID = "X-Request-ID2";
String xCorrelationID = "X-Correlation-ID2";
String oCPIToCountryCode = "US";
String oCPIToPartyId = "GRL";
Integer offset = 0;

sessionsPULLController.senderGetSessionsAsync(xRequestID, xCorrelationID, oCPIToCountryCode, oCPIToPartyId, null, null, null, null, offset, null).thenAccept(result -> {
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

