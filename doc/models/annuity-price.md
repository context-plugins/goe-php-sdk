
# Annuity Price

*This model accepts additional fields of type array.*

## Structure

`AnnuityPrice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `age` | `int` | Required | - | getAge(): int | setAge(int age): void |
| `value` | [`Value[]`](../../doc/models/value.md) | Required | - | getValue(): array | setValue(array value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\AnnuityPriceBuilder;
use GoeapiLib\Models\Builders\ValueBuilder;
use GoeapiLib\ApiHelper;

$annuityPrice = AnnuityPriceBuilder::init(
    50,
    [
        ValueBuilder::init(
            62,
            5.73354
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

