
# Value

*This model accepts additional fields of type array.*

## Structure

`Value`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `year` | `int` | Required | - | getYear(): int | setYear(int year): void |
| `rate` | `float` | Required | - | getRate(): float | setRate(float rate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\ValueBuilder;
use GoeapiLib\ApiHelper;

$value = ValueBuilder::init(
    62,
    5.73354
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

