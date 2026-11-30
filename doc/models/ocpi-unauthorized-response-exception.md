
# OCPI Unauthorized Response Exception

## Structure

`OCPIUnauthorizedResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StatusCode` | `Integer` | Optional | OCPI status code. | Integer getStatusCode() | setStatusCode(Integer statusCode) |
| `StatusMessage` | `String` | Optional | Human-readable error description. | String getStatusMessage() | setStatusMessage(String statusMessage) |
| `Timestamp` | `LocalDateTime` | Optional | - | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |

## Example

```java
try {
    // make the API call
} catch (OCPIUnauthorizedResponseException e) {
    e.printStackTrace();
} catch (ApiException e) {
    e.printStackTrace();
}
```

