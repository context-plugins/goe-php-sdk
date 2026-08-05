
# Upa Path Report Mod 1

<b>For the Modified Plan:</b><br>            GOE’s outputs including estimated portfolio path, wealth path, etc.

*This model accepts additional fields of type array.*

## Structure

`UpaPathReportMod1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `portfolioPath` | `?(int[])` | Required | GOE’s expected portfolio path across the investment tenure. | getPortfolioPath(): ?array | setPortfolioPath(?array portfolioPath): void |
| `wealthPath` | `?(float[])` | Required | Priority based path across the investment tenure. | getWealthPath(): ?array | setWealthPath(?array wealthPath): void |
| `worstCasePath` | `?(float[])` | Required | Represents the pessimistic scenario of a wealth path.                     The default value corresponds to 1% probability (99 percentile). This could be customized using the admin portal. | getWorstCasePath(): ?array | setWorstCasePath(?array worstCasePath): void |
| `bestCasePath` | `?(float[])` | Required | Represents the optimistic scenario of a wealth path. The default value corresponds to 1% probability (99 percentile).                     This could be customized using the admin portal. | getBestCasePath(): ?array | setBestCasePath(?array bestCasePath): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\UpaPathReportMod1Builder;
use GoeapiLib\ApiHelper;

$upaPathReportMod1 = UpaPathReportMod1Builder::init()
    ->portfolioPath(
        [
            175
        ]
    )
    ->wealthPath(
        [
            88.65,
            88.66,
            88.67
        ]
    )
    ->worstCasePath(
        [
            75.68,
            75.69
        ]
    )
    ->bestCasePath(
        [
            178.9
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

