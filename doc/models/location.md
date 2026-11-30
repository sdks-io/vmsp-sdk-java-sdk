
# Location

The Location object describes the location and its properties where a group of EVSEs
that belong together are installed. Typically, the Location object is the exact location
of the group of EVSEs, but it can also be the entrance of a parking garage which contains
these EVSEs. The exact way to reach each EVSE can be further specified by its own properties.

## Structure

`Location`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ChargingAccessibility` | `String` | Optional | Site accessibility by vehicle or program. This field is specific for Tesla chargers. | String getChargingAccessibility() | setChargingAccessibility(String chargingAccessibility) |
| `CountryCode` | `String` | Required | ISO-3166 alpha-2 country code of the CPO that 'owns' this Location.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` | String getCountryCode() | setCountryCode(String countryCode) |
| `PartyId` | `String` | Required | ID of the CPO that 'owns' this Location (following the ISO-15118 standard).<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | String getPartyId() | setPartyId(String partyId) |
| `Id` | `String` | Required | Uniquely identifies the location within the CPOs platform (and suboperator platforms). This field can never be changed, modified or renamed.<br><br>**Constraints**: *Maximum Length*: `64` | String getId() | setId(String id) |
| `Publish` | `boolean` | Required | Defines if a Location may be published on a website or app etc.<br>When the same location has EVSEs that may be published and may not be published,<br>two 'Locations' should be created. | boolean getPublish() | setPublish(boolean publish) |
| `Name` | `String` | Optional | Display name of the location.<br><br>**Constraints**: *Maximum Length*: `255` | String getName() | setName(String name) |
| `Address` | `String` | Required | Street/block name and house number if available.<br><br>**Constraints**: *Maximum Length*: `45` | String getAddress() | setAddress(String address) |
| `City` | `String` | Required | City or town.<br><br>**Constraints**: *Maximum Length*: `45` | String getCity() | setCity(String city) |
| `PostalCode` | `String` | Optional | Postal code of the location, may only be omitted when the location has no postal code.<br><br>**Constraints**: *Maximum Length*: `10` | String getPostalCode() | setPostalCode(String postalCode) |
| `State` | `String` | Optional | State or province of the location, only to be used when relevant.<br><br>**Constraints**: *Maximum Length*: `20` | String getState() | setState(String state) |
| `Province` | `String` | Optional | Province of the location, only to be used when relevant.<br><br>**Constraints**: *Maximum Length*: `100` | String getProvince() | setProvince(String province) |
| `Country` | `String` | Required | ISO 3166-1 alpha-3 code for the country of this location.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3` | String getCountry() | setCountry(String country) |
| `Coordinates` | [`GeoLocation`](../../doc/models/geo-location.md) | Required | This class defines the geo location of the Charge Point. The geodetic system to be used is WGS 84.<br>Five decimal places is seen as a minimum for GPS coordinates as this gives approximately 1 meter precision.<br>More is always better. Seven decimal places gives approximately 1cm precision. | GeoLocation getCoordinates() | setCoordinates(GeoLocation coordinates) |
| `RelatedLocations` | [`List<AdditionalGeoLocation>`](../../doc/models/additional-geo-location.md) | Optional | Geographical location of related points relevant to the user. | List<AdditionalGeoLocation> getRelatedLocations() | setRelatedLocations(List<AdditionalGeoLocation> relatedLocations) |
| `ParkingType` | [`ParkingTypeEnum`](../../doc/models/parking-type-enum.md) | Optional | Reflects the general type of the charge point's location. May be used for user information. | ParkingTypeEnum getParkingType() | setParkingType(ParkingTypeEnum parkingType) |
| `Evses` | [`List<EVSE>`](../../doc/models/evse.md) | Optional | List of EVSEs that belong to this Location. | List<EVSE> getEvses() | setEvses(List<EVSE> evses) |
| `HelpPhone` | `String` | Optional | Phone number for help or support at the location. New in OCPI 2.3.0.<br><br>**Constraints**: *Maximum Length*: `25` | String getHelpPhone() | setHelpPhone(String helpPhone) |
| `Directions` | [`List<DisplayText>`](../../doc/models/display-text.md) | Optional | Human-readable directions on how to reach the location. | List<DisplayText> getDirections() | setDirections(List<DisplayText> directions) |
| `Operator` | [`BusinessDetails`](../../doc/models/business-details.md) | Optional | Business details of an operator, suboperator, or owner. | BusinessDetails getOperator() | setOperator(BusinessDetails operator) |
| `Suboperator` | [`BusinessDetails`](../../doc/models/business-details.md) | Optional | Business details of an operator, suboperator, or owner. | BusinessDetails getSuboperator() | setSuboperator(BusinessDetails suboperator) |
| `Owner` | [`BusinessDetails`](../../doc/models/business-details.md) | Optional | Business details of an operator, suboperator, or owner. | BusinessDetails getOwner() | setOwner(BusinessDetails owner) |
| `Facilities` | [`List<FacilityEnum>`](../../doc/models/facility-enum.md) | Optional | Optional list of facilities this charging location directly belongs to. | List<FacilityEnum> getFacilities() | setFacilities(List<FacilityEnum> facilities) |
| `TimeZone` | `String` | Required | One of IANA tzdata's TZ-values representing the time zone of the location. Examples "Europe/Oslo", "Europe/Zurich".<br><br>**Constraints**: *Maximum Length*: `255` | String getTimeZone() | setTimeZone(String timeZone) |
| `OpeningTimes` | [`Hours`](../../doc/models/hours.md) | Optional | Opening and access hours of the location. | Hours getOpeningTimes() | setOpeningTimes(Hours openingTimes) |
| `ChargingWhenClosed` | `Boolean` | Optional | Indicates if the EVSEs are still charging outside the opening hours of the location. Default is true. | Boolean getChargingWhenClosed() | setChargingWhenClosed(Boolean chargingWhenClosed) |
| `Images` | [`List<Image>`](../../doc/models/image.md) | Optional | Links to images related to the location such as photos or logos. | List<Image> getImages() | setImages(List<Image> images) |
| `LastUpdated` | `LocalDateTime` | Required | Timestamp when this Location or one of its EVSEs or Connectors were last updated (or created). | LocalDateTime getLastUpdated() | setLastUpdated(LocalDateTime lastUpdated) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.GeoLocation;
import com.shell.apitest.models.Location;

Location location = new Location.Builder(
    "country_code4",
    "party_id6",
    "id4",
    false,
    "address0",
    "city6",
    "country8",
    new GeoLocation.Builder(
        "50.770774",
        "-126.104965"
    )
    .build(),
    "time_zone6",
    DateTimeHelper.fromRfc8601DateTime("2016-03-13T12:52:32.123Z")
)
.chargingAccessibility("charging_accessibility4")
.name("name4")
.postalCode("postal_code6")
.state("state0")
.province("province2")
.build();
```

