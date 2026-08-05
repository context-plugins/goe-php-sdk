
# Assets Held Away Info

*This model accepts additional fields of type array.*

## Structure

`AssetsHeldAwayInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | All objects should have Unique names | getName(): string | setName(string name): void |
| `expectedDateOfLiquidity` | `string` | Required | Future date when this asset will convert into assets available for GOE advice | getExpectedDateOfLiquidity(): string | setExpectedDateOfLiquidity(string expectedDateOfLiquidity): void |
| `expectedValueAtLiquidity` | `float` | Required | Value expected at liquidation date<br><br>**Constraints**: `>= 0` | getExpectedValueAtLiquidity(): float | setExpectedValueAtLiquidity(float expectedValueAtLiquidity): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\AssetsHeldAwayInfoBuilder;
use GoeapiLib\ApiHelper;

$assetsHeldAwayInfo = AssetsHeldAwayInfoBuilder::init(
    'real-estate',
    '01-01-2030',
    300000
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

