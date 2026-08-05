
# Ews Goal Profile Item

*This model accepts additional fields of type array.*

## Structure

`EwsGoalProfileItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalAmount` | `float` | Required | The withdrawal amount for the goal, disbursed at every cashflow date from the goal start date to the goal end date.<br><br>**Constraints**: `>= 0` | getGoalAmount(): float | setGoalAmount(float goalAmount): void |
| `bequestAmount` | `?float` | Optional | The final wealth amount withdrawn at the investment end date, in addition to the goal amount. This number has to be zero or greater than zero if not null.<br><br>**Default**: `0` | getBequestAmount(): ?float | setBequestAmount(?float bequestAmount): void |
| `goalStartDate` | `string` | Required | The date when the goal begins to be realized. | getGoalStartDate(): string | setGoalStartDate(string goalStartDate): void |
| `goalEndDate` | `string` | Required | The date when the goal realization ends. For regular scenarios, the end date is the same as the goal start date. | getGoalEndDate(): string | setGoalEndDate(string goalEndDate): void |
| `goalId` | `string` | Required | A unique identifier for each goal. | getGoalId(): string | setGoalId(string goalId): void |
| `goalName` | `?string` | Optional | A descriptive name for the goal to aid identification. | getGoalName(): ?string | setGoalName(?string goalName): void |
| `goalType` | `?string` | Optional | Type of goal used to map accounts to the goals. | getGoalType(): ?string | setGoalType(?string goalType): void |
| `goalPriority` | [`string(Goalpriority)`](../../doc/models/goalpriority.md) | Required | Specifies the importance level of the goal for the investor. Priority order: Need > Want > Wish > Dream > Desire | getGoalPriority(): string | setGoalPriority(string goalPriority): void |
| `scenarioType` | [`string(Scenariotype)`](../../doc/models/scenariotype.md) | Required | Specifies the goal scenario type. Same as in RunPipe API. | getScenarioType(): string | setScenarioType(string scenarioType): void |
| `goalFrequency` | [`string(Goalfrequency)`](../../doc/models/goalfrequency.md) | Required | Specifies the frequency at which goal withdrawals occur. | getGoalFrequency(): string | setGoalFrequency(string goalFrequency): void |
| `goalRank` | `?int` | Optional | The numerical priority rank assigned to the goal | getGoalRank(): ?int | setGoalRank(?int goalRank): void |
| `currentPortfolioId` | `?int` | Optional | The existing portfolio ID recommended for the goal in the previous EWS call, used for swing calculations. | getCurrentPortfolioId(): ?int | setCurrentPortfolioId(?int currentPortfolioId): void |
| `portfolioSetLabel` | `?string` | Optional | The configuration and portfolio set associated with the goal | getPortfolioSetLabel(): ?string | setPortfolioSetLabel(?string portfolioSetLabel): void |
| `accountMapping` | [EwsAccountMappingItem](../../doc/models/ews-account-mapping-item.md)[]\|null | Optional | This is a container for any-of cases. | getAccountMapping(): ?array | setAccountMapping(?array accountMapping): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EwsGoalProfileItemBuilder;
use GoeapiLib\Models\Goalpriority;
use GoeapiLib\Models\Scenariotype;
use GoeapiLib\Models\Goalfrequency;
use GoeapiLib\ApiHelper;

$ewsGoalProfileItem = EwsGoalProfileItemBuilder::init(
    187.26,
    'goalStartDate8',
    'goalEndDate4',
    'goalId0',
    Goalpriority::WANT,
    Scenariotype::REGULAR,
    Goalfrequency::MONTHLY
)
    ->bequestAmount(0)
    ->goalName('goalName6')
    ->goalType('goalType4')
    ->goalRank(244)
    ->currentPortfolioId(48)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

