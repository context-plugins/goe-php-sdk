
# Ews Goal Split Lumpsum Item

*This model accepts additional fields of type array.*

## Structure

`EwsGoalSplitLumpsumItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalId` | `string` | Required | Goal receiving lumpsum | getGoalId(): string | setGoalId(string goalId): void |
| `value` | `float` | Required | Lumpsum amount<br><br>**Constraints**: `>= 0` | getValue(): float | setValue(float value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EwsGoalSplitLumpsumItemBuilder;
use GoeapiLib\ApiHelper;

$ewsGoalSplitLumpsumItem = EwsGoalSplitLumpsumItemBuilder::init(
    'goalId4',
    27.04
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

