
# Path Report 1

Captures lookforward portfolio and wealth paths as calcualted by the GOE engine.

*This model accepts additional fields of type array.*

## Structure

`PathReport1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `portfolioPath` | `int[]` | Required | GOE’s expected portfolio path across the goal tenure (corresponding to the beginning of each reallocation date). <br>         Note: Represents the portfolios to be allocated into at the beginning of each re-allocation date.Asset class allocations         corresponding to the portfolio indexes to be shown on the front end | getPortfolioPath(): array | setPortfolioPath(array portfolioPath): void |
| `wealthPath` | [`WealthPath2`](../../doc/models/wealth-path-2.md) | Required | Priority based path of wealth across the investment tenure         (corresponding to the end of each reallocation date).  If additional wealth paths are         requested, a dictionary of 3 wealth paths and wealth path percentiles is returned – covered in the next 2 rows         The probability levels can be configured. | getWealthPath(): WealthPath2 | setWealthPath(WealthPath2 wealthPath): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\PathReport1Builder;
use GoeapiLib\Models\Builders\WealthPath2Builder;
use GoeapiLib\ApiHelper;

$pathReport1 = PathReport1Builder::init(
    [
        167,
        168
    ],
    WealthPath2Builder::init()
        ->default(
            [
                94.4
            ]
        )
        ->pessimistic(
            [
                35.74,
                35.75,
                35.76
            ]
        )
        ->optimistic(
            [
                210.96,
                210.97
            ]
        )
        ->defaultPercentile('defaultPercentile6')
        ->pessimisticPercentile('pessimisticPercentile4')
        ->optimisticPercentile('optimisticPercentile6')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

