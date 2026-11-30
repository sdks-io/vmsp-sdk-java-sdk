
# V3 Locations Response 1

## Structure

`V3LocationsResponse1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `StatusCode` | `int` | Required | OCPI status code, 1000 for success. | int getStatusCode() | setStatusCode(int statusCode) |
| `StatusMessage` | `String` | Optional | An optional status message which may help when debugging. | String getStatusMessage() | setStatusMessage(String statusMessage) |
| `Timestamp` | `LocalDateTime` | Required | The time this message was generated. | LocalDateTime getTimestamp() | setTimestamp(LocalDateTime timestamp) |
| `Data` | [`Location1`](../../doc/models/location-1.md) | Optional | Response data object or list of objects. | Location1 getData() | setData(Location1 data) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.GeoLocation;
import com.shell.apitest.models.Location1;
import com.shell.apitest.models.V3LocationsResponse1;

V3LocationsResponse1 v3LocationsResponse1 = new V3LocationsResponse1.Builder(
    1000,
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.statusMessage("status_message0")
.data(new Location1.Builder(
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
    .build())
.build();
```

