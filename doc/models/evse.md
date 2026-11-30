
# EVSE

The EVSE object describes the part that controls the power supply to a single EV in a single session.
It always belongs to a Location object. The object only contains directions to get from the location
itself to the EVSE (i.e. floor, physical_reference or directions).
An EVSE object has a list of Connectors which can not be used simultaneously: only one connector
per EVSE can be used at the time.

## Structure

`EVSE`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Uid` | `String` | Required | Uniquely identifies the EVSE within the CPOs platform (and suboperator platforms).<br>This field can never be changed, modified or renamed. This is the 'technical' identification<br>of the EVSE, not to be used as 'human readable' identification, use the field evse_id for that.<br><br>**Constraints**: *Maximum Length*: `36` | String getUid() | setUid(String uid) |
| `EvseId` | `String` | Optional | Compliant with the following specification for EVSE ID: "E-mobility ID-codes: the purpose of IDs, ID usage and ID format" (https://evroaming.org/contract-evse-ids/).<br>Optional because: if an evse_id is to be re-used in the real world, the evse_id can be removed<br>from an EVSE object if the status is set to REMOVED.<br><br>**Constraints**: *Maximum Length*: `48` | String getEvseId() | setEvseId(String evseId) |
| `Status` | [`StatusEnum`](../../doc/models/status-enum.md) | Required | The status of an EVSE. | StatusEnum getStatus() | setStatus(StatusEnum status) |
| `StatusSchedule` | [`List<StatusSchedule>`](../../doc/models/status-schedule.md) | Optional | Indicates a planned status update of the EVSE. | List<StatusSchedule> getStatusSchedule() | setStatusSchedule(List<StatusSchedule> statusSchedule) |
| `Capabilities` | [`List<CapabilityEnum>`](../../doc/models/capability-enum.md) | Optional | List of functionalities that the EVSE is capable of. | List<CapabilityEnum> getCapabilities() | setCapabilities(List<CapabilityEnum> capabilities) |
| `Connectors` | [`List<Connector>`](../../doc/models/connector.md) | Required | List of available connectors on the EVSE.<br><br>**Constraints**: *Minimum Items*: `1` | List<Connector> getConnectors() | setConnectors(List<Connector> connectors) |
| `FloorLevel` | `String` | Optional | Level on which the Charge Point is located (in garage buildings) in the locally displayed numbering scheme.<br><br>**Constraints**: *Maximum Length*: `4` | String getFloorLevel() | setFloorLevel(String floorLevel) |
| `Coordinates` | [`GeoLocation`](../../doc/models/geo-location.md) | Optional | This class defines the geo location of the Charge Point. The geodetic system to be used is WGS 84.<br>Five decimal places is seen as a minimum for GPS coordinates as this gives approximately 1 meter precision.<br>More is always better. Seven decimal places gives approximately 1cm precision. | GeoLocation getCoordinates() | setCoordinates(GeoLocation coordinates) |
| `PhysicalReference` | `String` | Optional | A number/string printed on the outside of the EVSE for visual identification.<br><br>**Constraints**: *Maximum Length*: `100` | String getPhysicalReference() | setPhysicalReference(String physicalReference) |
| `Directions` | [`List<DisplayText>`](../../doc/models/display-text.md) | Optional | Multi-language human-readable directions when more detailed information on how to reach the EVSE from the Location is required. | List<DisplayText> getDirections() | setDirections(List<DisplayText> directions) |
| `ParkingRestrictions` | [`List<ParkingRestrictionEnum>`](../../doc/models/parking-restriction-enum.md) | Optional | All applicable restrictions on who can charge at the EVSE, apart from those related to the vehicle type. | List<ParkingRestrictionEnum> getParkingRestrictions() | setParkingRestrictions(List<ParkingRestrictionEnum> parkingRestrictions) |
| `Images` | [`List<Image>`](../../doc/models/image.md) | Optional | Links to images related to the EVSE such as photos or logos. | List<Image> getImages() | setImages(List<Image> images) |
| `LastUpdated` | `LocalDateTime` | Required | Timestamp when this EVSE or one of its Connectors was last updated (or created). | LocalDateTime getLastUpdated() | setLastUpdated(LocalDateTime lastUpdated) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.CapabilityEnum;
import com.shell.apitest.models.Connector;
import com.shell.apitest.models.ConnectorFormatEnum;
import com.shell.apitest.models.ConnectorTypeEnum;
import com.shell.apitest.models.EVSE;
import com.shell.apitest.models.GeoLocation;
import com.shell.apitest.models.PowerTypeEnum;
import com.shell.apitest.models.StatusEnum;
import com.shell.apitest.models.StatusSchedule;
import java.util.Arrays;

EVSE eVSE = new EVSE.Builder(
    "uid2",
    StatusEnum.REMOVED,
    Arrays.asList(
        new Connector.Builder(
            "id8",
            ConnectorTypeEnum.DOMESTIC_C,
            ConnectorFormatEnum.SOCKET,
            PowerTypeEnum.AC_2_PHASE,
            152,
            18,
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
        )
        .maxElectricPower(34)
        .tariffIds(Arrays.asList(
                "tariff_ids7",
                "tariff_ids8",
                "tariff_ids9"
            ))
        .tariffId("tariff_id2")
        .termsAndConditions("terms_and_conditions2")
        .build()
    ),
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.evseId("evse_id4")
.statusSchedule(Arrays.asList(
        new StatusSchedule.Builder(
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
            StatusEnum.RESERVED
        )
        .periodEnd(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
        .build(),
        new StatusSchedule.Builder(
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
            StatusEnum.RESERVED
        )
        .periodEnd(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
        .build(),
        new StatusSchedule.Builder(
            DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"),
            StatusEnum.RESERVED
        )
        .periodEnd(DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z"))
        .build()
    ))
.capabilities(Arrays.asList(
        CapabilityEnum.DEBIT_CARD_PAYABLE,
        CapabilityEnum.CREDIT_CARD_PAYABLE
    ))
.floorLevel("floor_level6")
.coordinates(new GeoLocation.Builder(
        "latitude4",
        "longitude4"
    )
    .build())
.build();
```

