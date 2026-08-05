
# Goal Profile Goe for Taxes Attr

*This model accepts additional fields of type array.*

## Structure

`GoalProfileGoeForTaxesAttr`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalId` | `string` | Required | Uniquely identifies a goal | getGoalId(): string | setGoalId(string goalId): void |
| `startDate` | `string` | Required | Start date of the withdrawals | getStartDate(): string | setStartDate(string startDate): void |
| `endDate` | `string` | Required | End date of the withdrawals | getEndDate(): string | setEndDate(string endDate): void |
| `priority` | [`string(Priority1)`](../../doc/models/priority-1.md) | Required | Used to classify a goal in, usually, one of the following categories.  <br>                        Priority Name&emsp; Desired Probability  <br>                        Need&emsp;&emsp;&emsp;&emsp;&emsp;85%  <br>                        Want&emsp;&emsp;&emsp;&emsp;&emsp;70%  <br>                        Wish&emsp;&emsp;&emsp;&emsp;&emsp;60%  <br>                        Dream&emsp;&emsp;&emsp;&emsp;50%  <br>                        The priority of a goal affects the recommendation. The recommendation is calibrated to the desired probability of a priority. <br>                        Note:  <br>                        In case of multiple goals, the priority of the plan is determined by the highest priority goal within the plan | getPriority(): string | setPriority(string priority): void |
| `goalPurpose` | `string` | Required | Used to especially identify “education” goals i.e., 529 accounts.                        For MVP, this field has no impact on computations. | getGoalPurpose(): string | setGoalPurpose(string goalPurpose): void |
| `goalAmt` | `float[]` | Required | List of withdrawals associated with a goal.                        The first withdrawal occurs on the “startDate”. The last withdrawal occurs on “endDate”. <br>                        Important:  <br>                        All intermittent withdrawals are assumed to occur on the “cashflowDate” | getGoalAmt(): array | setGoalAmt(array goalAmt): void |
| `scenarioType` | `string` | Required | “regular” or “retirement” depending on the type of goal.                        A regular goal often has a single withdrawal while a retirement goal has series of withdrawals. | getScenarioType(): string | setScenarioType(string scenarioType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoalProfileGoeForTaxesAttrBuilder;
use GoeapiLib\Models\Priority1;
use GoeapiLib\ApiHelper;

$goalProfileGoeForTaxesAttr = GoalProfileGoeForTaxesAttrBuilder::init(
    'Goal1',
    '19-09-2023',
    '01-11-2032',
    Priority1::NEED,
    'Non-education',
    [
        63322,
        65822,
        98397,
        191049,
        193780,
        196593,
        196593,
        196593,
        196593,
        196593
    ],
    'retirement'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

