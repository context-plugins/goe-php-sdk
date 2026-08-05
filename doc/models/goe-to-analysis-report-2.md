
# Goe to Analysis Report 2

This section gives details of the GOE run for the original plan.

*This model accepts additional fields of type array.*

## Structure

`GoeToAnalysisReport2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `bankruptcyMsg` | `string` | Required | Message flagging an expected bankruptcy (goal running out of money) in any year. <br>                    Note:  <br>                    If ‘NA’, bankruptcy is unlikely to happen during the goal tenure.                     In bankruptcy cases, response would be of the format: <br>                    There is more than 75% probability of going bankrupt after year 10 | getBankruptcyMsg(): string | setBankruptcyMsg(string bankruptcyMsg): void |
| `currentGoalProbability` | `float` | Required | GOE’s estimated probability to achieve the goal target wealth. <br>                    Note:  <br>                    To be displayed as 63% (rounded with no decimals) | getCurrentGoalProbability(): float | setCurrentGoalProbability(float currentGoalProbability): void |
| `expectedTaxesForCurrentYear` | [`GoeToExpectedTaxesForCurrentYear2`](../../doc/models/goe-to-expected-taxes-for-current-year-2.md) | Required | Details of the taxes as received from LifeYield. <br>                    Note: <br>                    The taxes pertain to accounts that are under GOE’s discretion & are computed, in this dictionary, only for current financial year. | getExpectedTaxesForCurrentYear(): GoeToExpectedTaxesForCurrentYear2 | setExpectedTaxesForCurrentYear(GoeToExpectedTaxesForCurrentYear2 expectedTaxesForCurrentYear): void |
| `isGoalRealistic` | `bool` | Required | To understand if the goal probability is more                     than 35% (This is a configurable field). <br>                    Note: If ‘false’, goal is                     unrealistic. | getIsGoalRealistic(): bool | setIsGoalRealistic(bool isGoalRealistic): void |
| `meetGoalPriority` | `bool` | Required | Checks if goal probability is more than the                     target probability corresponding to the goal                     priority – Target probabilities for all goal                     priorities (Need, Want, Wish and Dream, Desire) are                     set in the GOE config. <br>                     Note: If ‘true’, goal                     probability achieves the                     target probability.                     If ‘false’, goal probability                     falls short of the target                     probability. | getMeetGoalPriority(): bool | setMeetGoalPriority(bool meetGoalPriority): void |
| `oneTimeTopUp` | `array` | Required | Recommendations based on available accounts. Two objectives of recommendations: <br>                    1.	Ensure the probability of withdrawal from the taxable account is greater than the priority of the goal (pre-59.5Y). This is applicable if the user has taxable account with TDA / Roth account. <br>                    2.	Add money to the retirement accounts if the current threshold for contributing to retirement accounts is not met. | getOneTimeTopUp(): array | setOneTimeTopUp(array oneTimeTopUp): void |
| `proposedTradesCurrentYear` | [`ProposedTradesCurrentYearInfo2`](../../doc/models/proposed-trades-current-year-info-2.md) | Required | Details of trade as of today i.e., current date & end of the year | getProposedTradesCurrentYear(): ProposedTradesCurrentYearInfo2 | setProposedTradesCurrentYear(ProposedTradesCurrentYearInfo2 proposedTradesCurrentYear): void |
| `recommendedPortfolioId` | `int` | Required | GOE’s current recommended portfolio index. <br>                    Note: Can be between 1                     to 16. Also subject to                     investor’s risk profile: for                     example, conservative                     investors have access to                    1-8 portfolios while                     Aggressive investors have                     access to 1-16. | getRecommendedPortfolioId(): int | setRecommendedPortfolioId(int recommendedPortfolioId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoeToAnalysisReport2Builder;
use GoeapiLib\Models\Builders\GoeToExpectedTaxesForCurrentYear2Builder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\ProposedTradesCurrentYearInfo2Builder;
use GoeapiLib\Models\Builders\GoeToEndOfCurrentYearBuilder;
use GoeapiLib\Models\Builders\GoeToAccountResponseBuilder;
use GoeapiLib\Models\Builders\TradeInfoBuilder;
use GoeapiLib\Models\Builders\TodayTradesInfoBuilder;

$goeToAnalysisReport2 = GoeToAnalysisReport2Builder::init(
    'NA',
    0.6504,
    GoeToExpectedTaxesForCurrentYear2Builder::init(
        0,
        0,
        0,
        0,
        0.15,
        0.15,
        0.15,
        0.15
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    false,
    false,
    ApiHelper::deserialize('{"T":135040.0}'),
    ProposedTradesCurrentYearInfo2Builder::init(
        GoeToEndOfCurrentYearBuilder::init(
            [
                GoeToAccountResponseBuilder::init(
                    'T',
                    [
                        TradeInfoBuilder::init(
                            'S',
                            'CASH',
                            'cusip4',
                            29178,
                            10748.399065,
                            'phase2'
                        )
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build()
                    ]
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        TodayTradesInfoBuilder::init(
            [
                GoeToAccountResponseBuilder::init(
                    'T',
                    [
                        TradeInfoBuilder::init(
                            'S',
                            'CASH',
                            'cusip4',
                            29178,
                            10748.399065,
                            'phase2'
                        )
                            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                            ->build()
                    ]
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    16
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

