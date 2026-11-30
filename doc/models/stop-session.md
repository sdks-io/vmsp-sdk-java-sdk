
# Stop Session

Object to stop an ongoing session.

## Structure

`StopSession`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ResponseUrl` | `String` | Required | URL that the CommandResult POST should be sent to. This URL might contain a unique ID to be able to distinguish between StopSession requests. | String getResponseUrl() | setResponseUrl(String responseUrl) |
| `SessionId` | `String` | Required | Session.id of the Session that is requested to be stopped.<br><br>**Constraints**: *Maximum Length*: `36` | String getSessionId() | setSessionId(String sessionId) |

## Example

```java
import com.shell.apitest.models.StopSession;

StopSession stopSession = new StopSession.Builder(
    "response_url4",
    "session_id4"
)
.build();
```

