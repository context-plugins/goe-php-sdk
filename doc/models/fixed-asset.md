
# Fixed Asset

*This model accepts additional fields of type array.*

## Structure

`FixedAsset`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | All objects should have Unique names | getName(): string | setName(string name): void |
| `currentValue` | `float` | Required | Present value of the particular asset.<br><br>**Constraints**: `>= 0` | getCurrentValue(): float | setCurrentValue(float currentValue): void |
| `currentComposition` | [`CompositionDic1`](../../doc/models/composition-dic-1.md) | Required | Present value of the particular asset | getCurrentComposition(): CompositionDic1 | setCurrentComposition(CompositionDic1 currentComposition): void |
| `expectedDateOfConversionToAum` | `string` | Required | Future date when this asset will convert into assets available for GOE advice. <br>             Must be in dd-mm-yyyy format | getExpectedDateOfConversionToAum(): string | setExpectedDateOfConversionToAum(string expectedDateOfConversionToAum): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\FixedAssetBuilder;
use GoeapiLib\Models\Builders\CompositionDic1Builder;
use GoeapiLib\ApiHelper;

$fixedAsset = FixedAssetBuilder::init(
    'Aha-1',
    75000,
    CompositionDic1Builder::init(
        0.45,
        0.02,
        0.53
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    '23-08-2025'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

