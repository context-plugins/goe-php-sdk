
# Upa Path Report 1

<b>For the Original Plan:</b>            GOE’s outputs including estimated portfolio path, wealth path, etc.

*This model accepts additional fields of type array.*

## Structure

`UpaPathReport1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `portfolioPath` | `int[]` | Required | GOE’s expected portfolio path across the investment tenure. | getPortfolioPath(): array | setPortfolioPath(array portfolioPath): void |
| `wealthPath` | `?(float[])` | Required | Priority based path across the investment tenure. | getWealthPath(): ?array | setWealthPath(?array wealthPath): void |
| `worstCasePath` | `?(float[])` | Required | Represents the pessimistic scenario of a wealth path.                     The default value corresponds to 1% probability (99 percentile). This could be customized using the admin portal. | getWorstCasePath(): ?array | setWorstCasePath(?array worstCasePath): void |
| `bestCasePath` | `?(float[])` | Required | Represents the optimistic scenario of a wealth path. The default value corresponds to 1% probability (99 percentile).                     This could be customized using the admin portal. | getBestCasePath(): ?array | setBestCasePath(?array bestCasePath): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\UpaPathReport1Builder;
use GoeapiLib\ApiHelper;

$upaPathReport1 = UpaPathReport1Builder::init(
    [
        33,
        34
    ]
)
    ->wealthPath(
        [
            215.35,
            215.36
        ]
    )
    ->worstCasePath(
        [
            202.38
        ]
    )
    ->bestCasePath(
        [
            206.4,
            206.41
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

