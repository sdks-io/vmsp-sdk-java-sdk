
# Signed Value

This class contains the signed and the plain/unsigned data.
By decoding the data, the receiver can check if the content has not been altered.

## Structure

`SignedValue`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Nature` | `String` | Required | Nature of the value, in other words, the event this value belongs to.<br>Possible values: Start (value at the start of the Session), End (signed value at<br>the end of the Session), Intermediate (signed values taken during the Session).<br><br>**Constraints**: *Maximum Length*: `32` | String getNature() | setNature(String nature) |
| `PlainData` | `String` | Required | The un-encoded string of data. The format of the content depends on the EncodingMethod field.<br><br>**Constraints**: *Maximum Length*: `512` | String getPlainData() | setPlainData(String plainData) |
| `SignedData` | `String` | Required | Blob of signed data, base64 encoded. The format of the content depends on the EncodingMethod field.<br><br>**Constraints**: *Maximum Length*: `5000` | String getSignedData() | setSignedData(String signedData) |

## Example

```java
import com.shell.apitest.models.SignedValue;

SignedValue signedValue = new SignedValue.Builder(
    "nature8",
    "plain_data0",
    "signed_data6"
)
.build();
```

