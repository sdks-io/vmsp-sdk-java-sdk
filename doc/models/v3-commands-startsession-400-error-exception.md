
# V3 Commands STARTSESSION 400 Error Exception

## Structure

`V3CommandsSTARTSESSION400ErrorException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. | int getStatusCode() | setStatusCode(int statusCode) |
| `StatusMessage` | `String` | Optional | An optional status message which may help when debugging. | String getStatusMessage() | setStatusMessage(String statusMessage) |
| `Timestamp` | `LocalDateTime` | Required | The time this message was generated. | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |
| `Data` | `Object` | Optional | Response data object or list of objects. | Object getData() | setData(Object data) |

## Example

```java
try {
    // make the API call
} catch (V3CommandsSTARTSESSION400ErrorException e) {
    e.printStackTrace();
} catch (ApiException e) {
    e.printStackTrace();
}
```

