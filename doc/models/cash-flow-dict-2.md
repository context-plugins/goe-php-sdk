
# Cash Flow Dict 2

*This model accepts additional fields of type array.*

## Structure

`CashFlowDict2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | [`string(CashflowObjectType)`](../../doc/models/cashflow-object-type.md) | Required | Mandatory if cashflow list if defined. | getType(): string | setType(string type): void |
| `amount` | `float` | Required | Mandatory if cashflow list if defined.<br><br>**Constraints**: `>= 0` | getAmount(): float | setAmount(float amount): void |
| `startDate` | `?string` | Optional | Mandatory for all types if cashflow list if defined. Optional only when type is BEQUEST. Date in the format of "dd-mm-yyyy". For Bequest, if startDate and endDate are passed, they have to be same. | getStartDate(): ?string | setStartDate(?string startDate): void |
| `endDate` | `?string` | Optional | Mandatory for "CONTRIBUTION". For the remaining four, it is optional. Date in the format of "dd-mm-yyyy". When not passed, the end date of parent object will be considered in the algo. | getEndDate(): ?string | setEndDate(?string endDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\CashFlowDict2Builder;
use GoeapiLib\Models\CashflowObjectType;
use GoeapiLib\ApiHelper;

$cashFlowDict2 = CashFlowDict2Builder::init(
    CashflowObjectType::BEQUEST,
    25.16
)
    ->startDate('startDate4')
    ->endDate('endDate6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

