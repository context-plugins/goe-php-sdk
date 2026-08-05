
# Target Portfolio 2

Target portfolio defines the risk profile for AUA accounts in case user wants to use custom portfolio mode.

*This model accepts additional fields of type array.*

## Structure

`TargetPortfolio2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `meanReturn` | `?float` | Optional | Mean return value for the AUA account, in case user wants to use custom portfolio mode. | getMeanReturn(): ?float | setMeanReturn(?float meanReturn): void |
| `standardDeviation` | `?float` | Optional | Standard deviation for the AUA account, in case user wants to use custom portfolio mode. | getStandardDeviation(): ?float | setStandardDeviation(?float standardDeviation): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\TargetPortfolio2Builder;
use GoeapiLib\ApiHelper;

$targetPortfolio2 = TargetPortfolio2Builder::init()
    ->meanReturn(0.05)
    ->standardDeviation(0.01)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

