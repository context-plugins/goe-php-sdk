
# Wealth Path 2

Priority based path of wealth across the investment tenure         (corresponding to the end of each reallocation date).  If additional wealth paths are         requested, a dictionary of 3 wealth paths and wealth path percentiles is returned – covered in the next 2 rows         The probability levels can be configured.

*This model accepts additional fields of type array.*

## Structure

`WealthPath2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `default` | `?(float[])` | Required | Wealth paths corresponding to the priority-based probability level are returned. | getDefault(): ?array | setDefault(?array default): void |
| `pessimistic` | `?(float[])` | Required | Wealth paths corresponding to the Pessimistic probability level are returned | getPessimistic(): ?array | setPessimistic(?array pessimistic): void |
| `optimistic` | `?(float[])` | Required | Wealth paths corresponding to the Optimistic probability level are returned | getOptimistic(): ?array | setOptimistic(?array optimistic): void |
| `defaultPercentile` | `?string` | Required | Percentile values corresponding to default path. | getDefaultPercentile(): ?string | setDefaultPercentile(?string defaultPercentile): void |
| `pessimisticPercentile` | `?string` | Required | Percentile values corresponding to Pessimistic path. | getPessimisticPercentile(): ?string | setPessimisticPercentile(?string pessimisticPercentile): void |
| `optimisticPercentile` | `?string` | Required | Percentile values corresponding to Optimistic path. | getOptimisticPercentile(): ?string | setOptimisticPercentile(?string optimisticPercentile): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\WealthPath2Builder;
use GoeapiLib\ApiHelper;

$wealthPath2 = WealthPath2Builder::init()
    ->default(
        [
            95.9,
            95.91,
            95.92
        ]
    )
    ->pessimistic(
        [
            193.28
        ]
    )
    ->optimistic(
        [
            212.46
        ]
    )
    ->defaultPercentile('defaultPercentile4')
    ->pessimisticPercentile('pessimisticPercentile6')
    ->optimisticPercentile('optimisticPercentile6')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

