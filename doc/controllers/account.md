# Account

```java
AccountController accountController = client.getAccountController();
```

## Class Name

`AccountController`


# Get Account

Returns the account details for the authenticated user, including products, benefits, and eMAIDs.

```java
CompletableFuture<AccountResponse> getAccountAsync(
    final String xRequestID,
    final String xCorrelationID,
    final String xCustomerID)
```

## Authentication

This endpoint requires [ocpiAuthorization](../../doc/auth/custom-header-signature.md) **OR** [bearerAuthorization](../../doc/auth/oauth-2-bearer-token.md)

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `xRequestID` | `String` | Header, Required | Every request SHALL contain a unique request ID, the response to this request SHALL<br>contain the same ID. It is advised to use GUID/UUID as values. |
| `xCorrelationID` | `String` | Header, Required | Every request/response SHALL contain a unique correlation ID, every response to this<br>request SHALL contain the same ID. It is advised to use GUID/UUID as values.<br>When a Hub forwards a request to a party, the request SHALL contain the same<br>X-Correlation-ID HTTP header (with the same value). |
| `xCustomerID` | `String` | Header, Required | Unique customer ID. |

## Response Type

**200**: OK

[`AccountResponse`](../../doc/models/account-response.md)

## Example Usage

```java
String xRequestID = "X-Request-ID2";
String xCorrelationID = "X-Correlation-ID2";
String xCustomerID = "X-Customer-ID0";

accountController.getAccountAsync(xRequestID, xCorrelationID, xCustomerID).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    Throwable cause = exception.getCause();

    if (cause instanceof AccountsOCPIErrorResponseException) {
        AccountsOCPIErrorResponseException accountsOCPIErrorResponseException = (AccountsOCPIErrorResponseException) cause;
        accountsOCPIErrorResponseException.printStackTrace();
    } else if (cause instanceof AccountsOCPIUnauthorizedResponseException) {
        AccountsOCPIUnauthorizedResponseException accountsOCPIUnauthorizedResponseException = (AccountsOCPIUnauthorizedResponseException) cause;
        accountsOCPIUnauthorizedResponseException.printStackTrace();
    } else if (cause instanceof AccountsOCPIResponseException) {
        AccountsOCPIResponseException accountsOCPIResponseException = (AccountsOCPIResponseException) cause;
        accountsOCPIResponseException.printStackTrace();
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
| 400 | OCPI error response envelope. Error codes are returned based on account state. | [`AccountsOCPIErrorResponseException`](../../doc/models/accounts-ocpi-error-response-exception.md) |
| 401 | Authorization failed. | [`AccountsOCPIUnauthorizedResponseException`](../../doc/models/accounts-ocpi-unauthorized-response-exception.md) |
| 404 | The requested resource was not found. | [`AccountsOCPIResponseException`](../../doc/models/accounts-ocpi-response-exception.md) |
| 500 | OCPI error response envelope. Error codes are returned based on account state. | [`AccountsOCPIErrorResponseException`](../../doc/models/accounts-ocpi-error-response-exception.md) |

