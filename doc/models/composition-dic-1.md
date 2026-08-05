
# Composition Dic 1

Present value of the particular asset

*This model accepts additional fields of type array.*

## Structure

`CompositionDic1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `equity` | `float` | Required | % of equity / equity like assets in the asset. All three must add to 1<br><br>**Constraints**: `> 0`, `< 1` | getEquity(): float | setEquity(float equity): void |
| `debt` | `float` | Required | % of debt assets in the concerned asset. All three must add to 1<br><br>**Constraints**: `> 0`, `< 1` | getDebt(): float | setDebt(float debt): void |
| `other` | `float` | Required | % of any other assets in the asset. All three must add to 1<br><br>**Constraints**: `> 0`, `< 1` | getOther(): float | setOther(float other): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\CompositionDic1Builder;
use GoeapiLib\ApiHelper;

$compositionDic1 = CompositionDic1Builder::init(
    0.45,
    0.02,
    0.53
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

