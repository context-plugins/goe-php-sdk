
# Upa Analysis Report Mod 1

<b>For the modified Plan:</b><br>            GOE’s outputs including probability, portfolio advice, etc.

*This model accepts additional fields of type array.*

## Structure

`UpaAnalysisReportMod1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `currentGoalProbability` | `?float` | Required | GOE’s estimated probability to achieve the goal target wealth<br><br>**Constraints**: `>= 0` | getCurrentGoalProbability(): ?float | setCurrentGoalProbability(?float currentGoalProbability): void |
| `recommendedPortfolioId` | `int` | Required | GOE’s current recommended portfolio index. | getRecommendedPortfolioId(): int | setRecommendedPortfolioId(int recommendedPortfolioId): void |
| `meetGoalPriority` | `bool` | Required | Checks if goal probability is more than the target probability corresponding to the goal         goalAmt    priority – Target probabilities for all goal priorities (Need, Want, Wish and Dream) are set in the GOE config. | getMeetGoalPriority(): bool | setMeetGoalPriority(bool meetGoalPriority): void |
| `isGoalRealistic` | `bool` | Required | To understand if the goal probability is more than 35% (This is a configurable field). | getIsGoalRealistic(): bool | setIsGoalRealistic(bool isGoalRealistic): void |
| `oneTimeTopUp` | `float` | Required | Suggested one-time top-up amount that aims to improve the goal probability to meet the target goal probability. | getOneTimeTopUp(): float | setOneTimeTopUp(float oneTimeTopUp): void |
| `cashflowRecommendation` | [`CashflowRecommendation1`](../../doc/models/cashflow-recommendation-1.md) | Required | Cashflow recommendation is at the plan level.Note: -               Empty in case plan meets the target probability. | getCashflowRecommendation(): CashflowRecommendation1 | setCashflowRecommendation(CashflowRecommendation1 cashflowRecommendation): void |
| `bankruptcyMsg` | `string` | Required | Message flagging an expected bankruptcy (goal running out of money) in any year. | getBankruptcyMsg(): string | setBankruptcyMsg(string bankruptcyMsg): void |
| `goalsResponse` | [`UpaGoalResponse[]`](../../doc/models/upa-goal-response.md) | Required | - | getGoalsResponse(): array | setGoalsResponse(array goalsResponse): void |
| `comments` | `string` | Required | Comment would describe the modifications or % change in goal amount made to original goal amounts to meet the target goal probability. | getComments(): string | setComments(string comments): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\UpaAnalysisReportMod1Builder;
use GoeapiLib\Models\Builders\CashflowRecommendation1Builder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\UpaGoalResponseBuilder;
use GoeapiLib\Models\Priority3;

$upaAnalysisReportMod1 = UpaAnalysisReportMod1Builder::init(
    6,
    false,
    false,
    38859,
    CashflowRecommendation1Builder::init(
        0.0,
        2503,
        '01-01-2022',
        '01-01-2036',
        0.85
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    'NA',
    [
        UpaGoalResponseBuilder::init(
            'Goal1',
            [
                179.05
            ],
            '01-01-2021',
            '01-01-2031',
            Priority3::DREAM,
            [
                72.68,
                72.69
            ]
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    'To meet all goals optimally as per their assigned priorities Goal1 has been reduced by 100.0%, Goal2 has been reduced by 50.0% of its original value. The allocated portfolio has an 94.316% probability of meeting the modified goals'
)
    ->currentGoalProbability(10000)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

