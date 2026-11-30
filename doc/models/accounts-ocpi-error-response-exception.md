
# Accounts OCPI Error Response Exception

## Structure

`AccountsOCPIErrorResponseException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Data` | `Object` | Optional | - | Object getData() | setData(Object data) |
| `StatusCode` | `Integer` | Optional | - | Integer getStatusCode() | setStatusCode(Integer statusCode) |
| `StatusMessage` | `String` | Optional | - | String getStatusMessage() | setStatusMessage(String statusMessage) |
| `Timestamp` | `LocalDateTime` | Optional | - | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |

## Example

```java
try {
    // make the API call
} catch (AccountsOCPIErrorResponseException e) {
    e.printStackTrace();
} catch (ApiException e) {
    e.printStackTrace();
}
```

