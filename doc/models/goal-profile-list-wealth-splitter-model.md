
# Goal Profile List Wealth Splitter Model

*This model accepts additional fields of type array.*

## Structure

`GoalProfileListWealthSplitterModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalId` | `string` | Required | Unique identifier for each goal | getGoalId(): string | setGoalId(string goalId): void |
| `goalValue` | `float` | Required | Target goal amount | getGoalValue(): float | setGoalValue(float goalValue): void |
| `purpose` | `string` | Required | Type of goal (for example, ‘Children’s education, Vacation, etc.’) | getPurpose(): string | setPurpose(string purpose): void |
| `currWealth` | `float` | Required | Current wealth allocated for the goal when the Initial Wealth Splitter is being called or executed. | getCurrWealth(): float | setCurrWealth(float currWealth): void |
| `cashflowDate` | `?string` | Optional | Cashflow date of the goal - this is the date (year is ignored) on which infusions/withdrawals                                                                 would be realized for the goal. Format is "dd-mm-yyyy"                                                                  If not passed or value is null, the algorithm would consider the first reallocation date as the cashflow date. | getCashflowDate(): ?string | setCashflowDate(?string cashflowDate): void |
| `goalStartDate` | `?string` | Optional | Defines the goal's start date. Must be greater than or equal to the startDate field and in DD-MM-YYYY format. Default value is Null. | getGoalStartDate(): ?string | setGoalStartDate(?string goalStartDate): void |
| `goalPriority` | [`string(WeathSplitterGoalPriorityAttribute)`](../../doc/models/weath-splitter-goal-priority-attribute.md) | Required | Defines the importance a goal holds for a specific user. Order of priority is Need > Want > Wish > Dream  <br>         goalPriority can be from 1 to 4 levels. However, note that Goal priority defines the target probabilities and the loss threshold values.         For example, goals with a higher priority (e.g. Need) would have a higher target goal probability (85%) with a higher (aggressive) loss threshold value (slightly more than IW value) in the current set-up.         This needs to be re-mapped based on the number of goal-priority levels, in case of a change. | getGoalPriority(): string | setGoalPriority(string goalPriority): void |
| `cashflowType` | `string` | Required | Describes the cash flow frequency.                                         Valid input is ‘yearly’ or ‘monthly’.                                         This parameter is provided to account for real-world investors who might put in monthly infusions as opposed to yearly infusions.                                         Monthly infusions would be smaller in value (and hence easier to commit to) vs. yearly infusions. | getCashflowType(): string | setCashflowType(string cashflowType): void |
| `cashflow` | `float[]` | Required | Cashflow array – includes any cash infusions and/or withdrawals; length would depend on cashflow_type and the goal tenure | getCashflow(): array | setCashflow(array cashflow): void |
| `endDate` | `string` | Required | Defines the end date of goal.Valid input format is date – ‘dd-mm-yyyy’ | getEndDate(): string | setEndDate(string endDate): void |
| `scenarioType` | [`string(ScenarioType3)`](../../doc/models/scenario-type-3.md) | Required | Determines the type of the scenario, the suggested portfolio and the wealth glide path is created accordingly.                                             ‘regular’ for regular goals accumulation goals where cash flows are positive (contributions) and with a typical target wealth                                             ‘retirement’ for scenarios where a decumulation period is included: <br>                                             1.	Scenarios with an accumulation period (and an initial wealth) & positive cash flows followed by a decumulation period with withdrawals (negative cash flows) with or without an inheritance <br>                                             2.	Scenarios with an initial wealth followed by a decumulation period with or without an inheritance | getScenarioType(): string | setScenarioType(string scenarioType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoalProfileListWealthSplitterModelBuilder;
use GoeapiLib\Models\WeathSplitterGoalPriorityAttribute;
use GoeapiLib\Models\ScenarioType3;
use GoeapiLib\ApiHelper;

$goalProfileListWealthSplitterModel = GoalProfileListWealthSplitterModelBuilder::init(
    'Goal_1',
    1000000,
    'Saving',
    829415,
    WeathSplitterGoalPriorityAttribute::NEED,
    'monthly',
    [
        0,
        0,
        0,
        0
    ],
    '01-01-2033',
    ScenarioType3::RETIREMENT
)
    ->cashflowDate('15-06-2020')
    ->goalStartDate('goalStartDate4')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

