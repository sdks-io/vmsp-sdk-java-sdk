
# Emaid

## Structure

`Emaid`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Emaid` | `String` | Required | The eMAID string | String getEmaid() | setEmaid(String emaid) |
| `Vin` | `String` | Optional | Vehicle Identification Number | String getVin() | setVin(String vin) |
| `Pcid` | `String` | Optional | Payment Contract ID | String getPcid() | setPcid(String pcid) |
| `PkiContractStartDate` | `LocalDateTime` | Optional | PKI contract start date | LocalDateTime getPkiContractStartDate() | setPkiContractStartDate(LocalDateTime pkiContractStartDate) |
| `PkiContractEndDate` | `LocalDateTime` | Optional | PKI contract end date | LocalDateTime getPkiContractEndDate() | setPkiContractEndDate(LocalDateTime pkiContractEndDate) |
| `TypeOfEmaid` | [`TypeOfEmaidEnum`](../../doc/models/type-of-emaid-enum.md) | Required | The type of eMAID. | TypeOfEmaidEnum getTypeOfEmaid() | setTypeOfEmaid(TypeOfEmaidEnum typeOfEmaid) |
| `Status` | [`Status2Enum`](../../doc/models/status-2-enum.md) | Required | - | Status2Enum getStatus() | setStatus(Status2Enum status) |

## Example

```java
import com.shell.apitest.DateTimeHelper;
import com.shell.apitest.models.Emaid;
import com.shell.apitest.models.Status2Enum;
import com.shell.apitest.models.TypeOfEmaidEnum;

Emaid emaid = new Emaid.Builder(
    "EMAID-0012345678",
    TypeOfEmaidEnum.PLUG_AND_CHARGE,
    Status2Enum.DEACTIVATED
)
.vin("1HGCM82633A123456")
.pcid("PCID-A1B2C3D4E5")
.pkiContractStartDate(DateTimeHelper.fromRfc8601DateTime("2026-01-01T00:00:00Z"))
.pkiContractEndDate(DateTimeHelper.fromRfc8601DateTime("2026-12-31T00:00:00Z"))
.build();
```

