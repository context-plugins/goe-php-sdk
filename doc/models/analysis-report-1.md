
# Analysis Report 1

This section gives details of the GOE run for the original plan.

*This model accepts additional fields of type array.*

## Structure

`AnalysisReport1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `bankruptcyMsg` | `string` | Required | Message flagging an expected bankruptcy (goal running out of money) in any year.<br>                    Note: <br>                    If ‘NA’, bankruptcy is unlikely to happen during the goal tenure.                     In bankruptcy cases, response would be of the format:                      There is more than 75% probability of going bankrupt after year 10 | getBankruptcyMsg(): string | setBankruptcyMsg(string bankruptcyMsg): void |
| `currentGoalProbability` | `float` | Required | GOE’s estimated probability to achieve the goal target wealth.<br>                    Note: <br>                    To be displayed as 63% (rounded with no decimals) | getCurrentGoalProbability(): float | setCurrentGoalProbability(float currentGoalProbability): void |
| `expectedTaxesForCurrentYear` | [`ExpectedTaxesForCurrentYear2`](../../doc/models/expected-taxes-for-current-year-2.md) | Required | Details of the taxes as received from LifeYield.<br>                    Note:<br>                    The taxes pertain to accounts that are under GOE’s discretion & are computed, in this dictionary, only for current financial year. | getExpectedTaxesForCurrentYear(): ExpectedTaxesForCurrentYear2 | setExpectedTaxesForCurrentYear(ExpectedTaxesForCurrentYear2 expectedTaxesForCurrentYear): void |
| `isGoalRealistic` | `bool` | Required | To understand if the goal probability is more                     than 35% (This is a configurable field).<br>                    Note: <br>                    If ‘false’, goal is unrealistic. | getIsGoalRealistic(): bool | setIsGoalRealistic(bool isGoalRealistic): void |
| `meetGoalPriority` | `bool` | Required | Checks if goal probability is more than the                     target probability corresponding to the goal                     priority – Target probabilities for all goal                     priorities (Need, Want, Wish and Dream, Desire) are                     set in the GOE config.  <br>                    Note: <br>                    If ‘true’, goal                     probability achieves the                     target probability. <br>                    If ‘false’, goal probability                     falls short of the target                     probability. | getMeetGoalPriority(): bool | setMeetGoalPriority(bool meetGoalPriority): void |
| `oneTimeTopUp` | `array` | Required | Recommendations based on available accounts. <br>                     Note: <br>                     The retirement accounts for MVP are of the variety “401k”. <br>                     The max contribution amount recommendation is based solely on accounts available to GOE. | getOneTimeTopUp(): array | setOneTimeTopUp(array oneTimeTopUp): void |
| `proposedTradesCurrentYear` | [`ProposedTradesCurrentYear2`](../../doc/models/proposed-trades-current-year-2.md) | Required | Details of trade as of today i.e., current date & end of the year | getProposedTradesCurrentYear(): ProposedTradesCurrentYear2 | setProposedTradesCurrentYear(ProposedTradesCurrentYear2 proposedTradesCurrentYear): void |
| `recommendedPortfolioId` | `int` | Required | GOE’s current recommended portfolio index. | getRecommendedPortfolioId(): int | setRecommendedPortfolioId(int recommendedPortfolioId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\AnalysisReport1Builder;
use GoeapiLib\Models\Builders\ExpectedTaxesForCurrentYear2Builder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\ProposedTradesCurrentYear2Builder;
use GoeapiLib\Models\Builders\EndOfCurrentYearBuilder;
use GoeapiLib\Models\Builders\AccountResponseBuilder;
use GoeapiLib\Models\Builders\TradeBuilder;
use GoeapiLib\Models\Builders\TodayBuilder;

$analysisReport1 = AnalysisReport1Builder::init(
    'NA',
    0.6504,
    ExpectedTaxesForCurrentYear2Builder::init(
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
    ApiHelper::deserialize('{"D":0.0,"F":30000.0,"T":121043}'),
    ProposedTradesCurrentYear2Builder::init(
        EndOfCurrentYearBuilder::init(
            [
                AccountResponseBuilder::init(
                    'T',
                    [
                        TradeBuilder::init(
                            'S',
                            'CASH',
                            'cusip4',
                            29178,
                            10748.399065,
                            ''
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
        TodayBuilder::init(
            [
                AccountResponseBuilder::init(
                    'T',
                    [
                        TradeBuilder::init(
                            'S',
                            'CASH',
                            'cusip4',
                            29178,
                            10748.399065,
                            ''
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
    10
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

