
# Cash Flow Dict

*This model accepts additional fields of type array.*

## Structure

`CashFlowDict`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | `string` | Required | - | getType(): string | setType(string type): void |
| `amount` | `float` | Required | - | getAmount(): float | setAmount(float amount): void |
| `startDate` | `?string` | Optional | - | getStartDate(): ?string | setStartDate(?string startDate): void |
| `endDate` | `?string` | Optional | - | getEndDate(): ?string | setEndDate(?string endDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\CashFlowDictBuilder;
use GoeapiLib\ApiHelper;

$cashFlowDict = CashFlowDictBuilder::init(
    'type8',
    198.94
)
    ->startDate('startDate2')
    ->endDate('endDate4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

