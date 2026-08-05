
# Rmd Amount

*This model accepts additional fields of type array.*

## Structure

`RmdAmount`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `amount` | `float` | Required | - | getAmount(): float | setAmount(float amount): void |
| `memberId` | `string` | Required | - | getMemberId(): string | setMemberId(string memberId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\RmdAmountBuilder;
use GoeapiLib\ApiHelper;

$rmdAmount = RmdAmountBuilder::init(
    127.8,
    'memberId8'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

