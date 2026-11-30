
# Additional Geo Location

This class defines an additional geo location that is relevant for the Charge Point. The geodetic system to be used is WGS 84.

## Structure

`AdditionalGeoLocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Latitude` | `String` | Required | Latitude of the point in decimal degree. Example 50.770774. Decimal separator "." required.<br><br>**Constraints**: *Maximum Length*: `10`, *Pattern*: `-?[0-9]{1,2}\.[0-9]{5,7}` | String getLatitude() | setLatitude(String latitude) |
| `Longitude` | `String` | Required | Longitude of the point in decimal degree. Example -126.104965. Decimal separator "." required.<br><br>**Constraints**: *Maximum Length*: `11`, *Pattern*: `-?[0-9]{1,3}\.[0-9]{5,7}` | String getLongitude() | setLongitude(String longitude) |
| `Name` | [`DisplayText`](../../doc/models/display-text.md) | Optional | Multi-language text with a language code and text value. | DisplayText getName() | setName(DisplayText name) |

## Example

```java
import com.shell.apitest.models.AdditionalGeoLocation;
import com.shell.apitest.models.DisplayText;

AdditionalGeoLocation additionalGeoLocation = new AdditionalGeoLocation.Builder(
    "latitude6",
    "longitude6"
)
.name(new DisplayText.Builder(
        "language2",
        "text0"
    )
    .build())
.build();
```

