
# V3 Locations Response

## Structure

`V3LocationsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. | int getStatusCode() | setStatusCode(int statusCode) |
| `StatusMessage` | `String` | Optional | An optional status message which may help when debugging. | String getStatusMessage() | setStatusMessage(String statusMessage) |
| `Timestamp` | `LocalDateTime` | Required | The time this message was generated. | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |
| `Data` | [`List<Location>`](../../doc/models/location.md) | Optional | Response data object or list of objects. | List<Location> getData() | setData(List<Location> data) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.GeoLocation;
import com.shell.apitest.models.Location;
import com.shell.apitest.models.V3LocationsResponse;
import java.util.Arrays;

V3LocationsResponse v3LocationsResponse = new V3LocationsResponse.Builder(
    1000,
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.statusMessage("status_message2")
.data(Arrays.asList(
        new Location.Builder(
            "country_code0",
            "party_id2",
            "id0",
            false,
            "address6",
            "city0",
            "country4",
            new GeoLocation.Builder(
                "latitude4",
                "longitude4"
            )
            .build(),
            "time_zone2",
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
        )
        .chargingAccessibility("charging_accessibility0")
        .name("name0")
        .postalCode("postal_code2")
        .state("state6")
        .province("province4")
        .build()
    ))
.build();
```

