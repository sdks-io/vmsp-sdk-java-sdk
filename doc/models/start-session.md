
# Start Session

The eMSP provides a Token that has to be used by the Charge Point.

## Structure

`StartSession`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ResponseUrl` | `String` | Required | URL that the CommandResult POST should be sent to. This URL might contain a unique ID to be able to distinguish between StartSession requests. | String getResponseUrl() | setResponseUrl(String responseUrl) |
| `Token` | [`StartSessionToken`](../../doc/models/start-session-token.md) | Required | The Token object describes the token information of an eMSP. CPOs can use this to build<br>a cache of known Tokens. When a request to authorize comes from a Charge Point, the CPO<br>can check against this cache to know to which eMSP they can later send a CDR. | StartSessionToken getToken() | setToken(StartSessionToken token) |
| `LocationId` | `String` | Required | Location.id of the Location (belonging to the CPO this request is sent to) on which a session is to be started.<br><br>**Constraints**: *Maximum Length*: `64` | String getLocationId() | setLocationId(String locationId) |
| `EvseUid` | `String` | Required | EVSE.uid of the EVSE of this Location on which a session is to be started.<br><br>**Constraints**: *Maximum Length*: `36` | String getEvseUid() | setEvseUid(String evseUid) |
| `ConnectorId` | `String` | Optional | Optional Connector.id of the Connector of the EVSE on which a session is to be started. This field is required when the capability START_SESSION_CONNECTOR_REQUIRED is set on the EVSE.<br><br>**Constraints**: *Maximum Length*: `36` | String getConnectorId() | setConnectorId(String connectorId) |

## Example

```java
import com.shell.apitest.models.StartSession;
import com.shell.apitest.models.StartSessionToken;

StartSession startSession = new StartSession.Builder(
    "response_url2",
    new StartSessionToken.Builder(
        "contract_id4"
    )
    .build(),
    "location_id6",
    "evse_uid6"
)
.connectorId("connector_id8")
.build();
```

