
# Goal Profile

*This model accepts additional fields of type array.*

## Structure

`GoalProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalId` | `string` | Required | Goal identifier for individual goal. | getGoalId(): string | setGoalId(string goalId): void |
| `goalAmt` | `float[]` | Required | Accumulation only Goals: <br>              Target wealth value associated with the goal at end of goal tenure.               Accumulation & Decumulation, and decumulation/income goals: goal value (withdrawal) each year                  during the decumulation period. For subsequent calls, the goalAmt list needs to be updated based on the time that has elapsed.<br><br>**Constraints**: `>= 0` | getGoalAmt(): array | setGoalAmt(array goalAmt): void |
| `startDate` | `string` | Required | Accumulation Goals: beginning date of the goal - this is typically the date of initial investment for accumulation goals. For subsequent calls, the original start date for the goal needs to be passed.                           Accumulation & Decumulation, and decumulation/income goals: date when the first withdrawal/income starts. For subsequent calls, the original start date (date of first withdrawal) for the goal needs to be passed. | getStartDate(): string | setStartDate(string startDate): void |
| `endDate` | `string` | Required | Accumulation Goals: end date of the goal - when a lumpsum is due.                        Accumulation & Decumulation, and decumulation/income goals: date of last withdrawal. | getEndDate(): string | setEndDate(string endDate): void |
| `priority` | [`string(Priority)`](../../doc/models/priority.md) | Required | Defines the importance a goal holds for a specific user.          Order of priority is Need > Want > Wish > Dream. Goal priority defines the target probabilities and             the loss threshold values. For example, goals with a higher priority (e.g. Need) would have a                  higher target goal probability (85%) with a higher (aggressive) loss threshold value. | getPriority(): string | setPriority(string priority): void |
| `scenarioType` | [`string(Scenariotype2)`](../../doc/models/scenariotype-2.md) | Required | ‘regular’ for regular goals accumulation goals where cash flows are positive (contributions)             and with a typical target wealth.<br><br>            ‘retirement’ for scenarios where a decumulation period is included: <br>            1. Scenarios with an accumulation period (and an initial wealth) & positive cash flows followed by                 a decumulation period with withdrawals (negative cash flows) with or without an inheritance.<br>                    2. Scenarios with an initial wealth followed by a decumulation period with or without an inheritance. | getScenarioType(): string | setScenarioType(string scenarioType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoalProfileBuilder;
use GoeapiLib\Models\Priority;
use GoeapiLib\Models\Scenariotype2;
use GoeapiLib\ApiHelper;

$goalProfile = GoalProfileBuilder::init(
    'Goal1',
    [
        41400,
        41400,
        41400,
        41400,
        41400
    ],
    '01-01-2022',
    '01-01-2026',
    Priority::NEED,
    Scenariotype2::RETIREMENT
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

