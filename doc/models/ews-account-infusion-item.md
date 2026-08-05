
# Ews Account Infusion Item

*This model accepts additional fields of type array.*

## Structure

`EwsAccountInfusionItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `date` | `string` | Required | Date at which the contribution happens. | getDate(): string | setDate(string date): void |
| `value` | `float` | Required | Infusion value for the given date.<br><br>**Constraints**: `>= 0` | getValue(): float | setValue(float value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EwsAccountInfusionItemBuilder;
use GoeapiLib\ApiHelper;

$ewsAccountInfusionItem = EwsAccountInfusionItemBuilder::init(
    'date8',
    110.44
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

