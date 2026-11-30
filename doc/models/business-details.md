
# Business Details

Business details of an operator, suboperator, or owner.

## Structure

`BusinessDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Name` | `String` | Required | Name of the operator.<br><br>**Constraints**: *Maximum Length*: `100` | String getName() | setName(String name) |
| `Website` | `String` | Optional | Link to the operator's website. | String getWebsite() | setWebsite(String website) |
| `Logo` | [`Image`](../../doc/models/image.md) | Optional | This class references an image related to an EVSE in terms of a file name or url.<br>Per charge point an unlimited number of images of each type is allowed.<br>Recommended are at least two images where one is a network or provider logo and the second is a station photo. | Image getLogo() | setLogo(Image logo) |

## Example

```java
import com.shell.apitest.models.BusinessDetails;
import com.shell.apitest.models.Image;
import com.shell.apitest.models.ImageCategoryEnum;

BusinessDetails businessDetails = new BusinessDetails.Builder(
    "name8"
)
.website("website4")
.logo(new Image.Builder(
        "url8",
        ImageCategoryEnum.OTHER,
        "type6"
    )
    .thumbnail("thumbnail0")
    .width(88)
    .height(60)
    .build())
.build();
```

