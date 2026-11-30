
# Signed Data

This class contains all the information of the signed data. Which encoding method is used,
if needed, the public key and a list of signed values.

## Structure

`SignedData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `EncodingMethod` | `String` | Required | The name of the encoding used in the SignedData field. This is the name given to the encoding by a company or group of companies.<br><br>**Constraints**: *Maximum Length*: `36` | String getEncodingMethod() | setEncodingMethod(String encodingMethod) |
| `EncodingMethodVersion` | `Integer` | Optional | Version of the EncodingMethod (when applicable). | Integer getEncodingMethodVersion() | setEncodingMethodVersion(Integer encodingMethodVersion) |
| `PublicKey` | `String` | Optional | Public key used to sign the data, base64 encoded.<br><br>**Constraints**: *Maximum Length*: `512` | String getPublicKey() | setPublicKey(String publicKey) |
| `SignedValues` | [`List<SignedValue>`](../../doc/models/signed-value.md) | Required | One or more signed values.<br><br>**Constraints**: *Minimum Items*: `1` | List<SignedValue> getSignedValues() | setSignedValues(List<SignedValue> signedValues) |
| `Url` | `String` | Optional | URL that can be shown to an EV driver. This URL gives the EV driver the possibility to check the signed data from a charging session.<br><br>**Constraints**: *Maximum Length*: `512` | String getUrl() | setUrl(String url) |

## Example

```java
import com.shell.apitest.models.SignedData;
import com.shell.apitest.models.SignedValue;
import java.util.Arrays;

SignedData signedData = new SignedData.Builder(
    "encoding_method6",
    Arrays.asList(
        new SignedValue.Builder(
            "nature2",
            "plain_data4",
            "signed_data0"
        )
        .build()
    )
)
.encodingMethodVersion(236)
.publicKey("public_key4")
.url("url6")
.build();
```

