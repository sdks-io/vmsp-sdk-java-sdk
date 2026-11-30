
# OCPI Error Response Exception

## Structure

`OCPIErrorResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | `Object` | Optional | Optional additional error information.<br>Content is not strictly defined by OCPI and may be null. | Object getData() | setData(Object data) |
| `StatusCode` | `Integer` | Optional | OCPI status code.<br>Any value other than 1000 indicates an error. | Integer getStatusCode() | setStatusCode(Integer statusCode) |
| `StatusMessage` | `String` | Optional | Human-readable description of the error. | String getStatusMessage() | setStatusMessage(String statusMessage) |
| `Timestamp` | `LocalDateTime` | Optional | Timestamp when the error occurred. | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |

## Example

```java
try {
    // make the API call
} catch (OCPIErrorResponseException e) {
    e.printStackTrace();
} catch (ApiException e) {
    e.printStackTrace();
}
```

