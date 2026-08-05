
# Path Report Simulation Engine 2

Forward looking estimates of likely portfolios,                     wealth, withdrawals, and taxes

*This model accepts additional fields of type array.*

## Structure

`PathReportSimulationEngine2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `earlyWithdrawalPenalty` | `float` | Required | 10% penalty if the expected path has an early                     withdrawal incidence from the Roth account. | getEarlyWithdrawalPenalty(): float | setEarlyWithdrawalPenalty(float earlyWithdrawalPenalty): void |
| `endingWealth` | `array` | Required | Estimate of the ending wealth as of end of the                     year after accounting for all the infusions and                     withdrawals in the year. <br>                     Three estimates:                    “expected”, “optimistic”, and “pessimistic.” | getEndingWealth(): array | setEndingWealth(array endingWealth): void |
| `expectedTaxAmount` | `float` | Required | Expected Taxes due to following: <br>                     - Withdrawals <br>                     - Social Security <br>                     - RMD | getExpectedTaxAmount(): float | setExpectedTaxAmount(float expectedTaxAmount): void |
| `goalAmount` | `float` | Required | Post-tax withdrawal as requested by the                     participant for a given period | getGoalAmount(): float | setGoalAmount(float goalAmount): void |
| `period` | `int` | Required | Represents a financial year.<br>                    Note:<br>                    Period 1: represents the current financial year. | getPeriod(): int | setPeriod(int period): void |
| `portfolioId` | `int` | Required | Portfolio number for a given period | getPortfolioId(): int | setPortfolioId(int portfolioId): void |
| `rmdAmount` | [`RmdAmount[]`](../../doc/models/rmd-amount.md) | Required | Represents the RMD amount for a given period                    (if applicable). <br>                     This is based on the projected balance of the                     TDA account as of 31st December of the                     preceding year. | getRmdAmount(): array | setRmdAmount(array rmdAmount): void |
| `socialSecurityAmount` | [`RmdAmount[]`](../../doc/models/rmd-amount.md) | Required | Social security amounts to be received for each                     participant in a given period. <br>                     This amount is not an optimized amount, but                     an amount derived based on the custom age                     specified by the participant. <br>                     Please note that the social security amount is                     pre-tax | getSocialSecurityAmount(): array | setSocialSecurityAmount(array socialSecurityAmount): void |
| `withdrawalAmount` | `array` | Required | Three elements are part of the dictionary: <br>                     “taxableAccount”: withdrawal from taxable  account. <br>                     “tdaAmount”: withdrawal from TDA account. <br>                     “rothAccount”: withdrawal from Roth account. <br>                    The withdrawal sequencing is following: <br>                     Social Security (if any), RMD (if any), Taxable account, TDA account, and Roth Account                    In case of taxable accounts, due to the unpredictable nature of capital gains, <br>                     the desired withdrawal is taxed, but the taxes are not sourced. However, for TDA accounts, due to the                     predictability of the taxes - the withdrawals are escalated for taxes. | getWithdrawalAmount(): array | setWithdrawalAmount(array withdrawalAmount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\PathReportSimulationEngine2Builder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\RmdAmountBuilder;

$pathReportSimulationEngine2 = PathReportSimulationEngine2Builder::init(
    0,
    ApiHelper::deserialize('{"expected":221160.0,"optimistic":240110.0,"pessimistic":204004.0}'),
    0,
    67.4,
    2,
    16,
    [
        RmdAmountBuilder::init(
            127.8,
            'memberId8'
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    [
        RmdAmountBuilder::init(
            87.4,
            'memberId8'
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    ApiHelper::deserialize('{"D":0.0,"F":0.0,"T":0.0}')
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

