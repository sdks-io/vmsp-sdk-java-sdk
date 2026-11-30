
# Display Text

Multi-language text with a language code and text value.

## Structure

`DisplayText`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Language` | `String` | Required | Language Code ISO 639-1.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2` | String getLanguage() | setLanguage(String language) |
| `Text` | `String` | Required | Text to be displayed to an end user. No markup, html etc. allowed.<br><br>**Constraints**: *Maximum Length*: `512` | String getText() | setText(String text) |

## Example

```java
import com.shell.apitest.models.DisplayText;

DisplayText displayText = new DisplayText.Builder(
    "language2",
    "text0"
)
.build();
```

