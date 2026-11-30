
# Image

This class references an image related to an EVSE in terms of a file name or url.
Per charge point an unlimited number of images of each type is allowed.
Recommended are at least two images where one is a network or provider logo and the second is a station photo.

## Structure

`Image`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Url` | `String` | Required | URL from where the image data can be fetched through a web browser. | String getUrl() | setUrl(String url) |
| `Thumbnail` | `String` | Optional | URL from where a thumbnail of the image can be fetched through a web browser. | String getThumbnail() | setThumbnail(String thumbnail) |
| `Category` | [`ImageCategoryEnum`](../../doc/models/image-category-enum.md) | Required | The category of an image to obtain the correct usage in a user presentation. The category has to be set accordingly to the image content in order to guarantee the right usage. | ImageCategoryEnum getCategory() | setCategory(ImageCategoryEnum category) |
| `Type` | `String` | Required | Image type like: gif, jpeg, png, svg.<br><br>**Constraints**: *Maximum Length*: `4` | String getType() | setType(String type) |
| `Width` | `Integer` | Optional | Width of the full scale image. | Integer getWidth() | setWidth(Integer width) |
| `Height` | `Integer` | Optional | Height of the full scale image. | Integer getHeight() | setHeight(Integer height) |

## Example

```java
import com.shell.apitest.models.Image;
import com.shell.apitest.models.ImageCategoryEnum;

Image image = new Image.Builder(
    "url0",
    ImageCategoryEnum.OPERATOR,
    "type6"
)
.thumbnail("thumbnail2")
.width(228)
.height(120)
.build();
```

