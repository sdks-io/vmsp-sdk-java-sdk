
# Publish Token Type

Defines the set of values that identify a token to which a Location might be published.
At least one of the following fields SHALL be set: uid, visual_number, or group_id.
When uid is set, type SHALL also be set.
When visual_number is set, issuer SHALL also be set.

## Structure

`PublishTokenType`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Uid` | `String` | Optional | Unique ID by which this Token can be identified.<br><br>**Constraints**: *Maximum Length*: `36` | String getUid() | setUid(String uid) |
| `Type` | [`TokenTypeEnum`](../../doc/models/token-type-enum.md) | Optional | The type of token. | TokenTypeEnum getType() | setType(TokenTypeEnum type) |
| `VisualNumber` | `String` | Optional | Visual readable number/identification as printed on the Token (RFID card).<br><br>**Constraints**: *Maximum Length*: `64` | String getVisualNumber() | setVisualNumber(String visualNumber) |
| `Issuer` | `String` | Optional | Issuing company, most of the times the name of the company printed on the token (RFID card), not necessarily the eMSP.<br><br>**Constraints**: *Maximum Length*: `64` | String getIssuer() | setIssuer(String issuer) |
| `GroupId` | `String` | Optional | This ID groups a couple of tokens. This can be used to make two or more tokens work as one.<br><br>**Constraints**: *Maximum Length*: `36` | String getGroupId() | setGroupId(String groupId) |

## Example

```java
import com.shell.apitest.models.PublishTokenType;
import com.shell.apitest.models.TokenTypeEnum;

PublishTokenType publishTokenType = new PublishTokenType.Builder()
    .uid("uid8")
    .type(TokenTypeEnum.EMAID)
    .visualNumber("visual_number8")
    .issuer("issuer8")
    .groupId("group_id2")
    .build();
```

