
# Goal Response Item

*This model accepts additional fields of type array.*

## Structure

`GoalResponseItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalId` | `string` | Required | Goal identifier for individual goal. | getGoalId(): string | setGoalId(string goalId): void |
| `goal` | `string` | Required | Name of the goal | getGoal(): string | setGoal(string goal): void |
| `origCurrWealth` | `float` | Required | Original current wealth of the goal prior to executing Initial Wealth Splitter. | getOrigCurrWealth(): float | setOrigCurrWealth(float origCurrWealth): void |
| `minInitialNeeded` | `float` | Required | Minimum initial wealth needed to reach the desired goal probability. | getMinInitialNeeded(): float | setMinInitialNeeded(float minInitialNeeded): void |
| `wealthSplit` | `float` | Required | Ideal wealth split suggested by the splitter for each goal. It displays 0 when there is no lumpsum left after funding other goals. | getWealthSplit(): float | setWealthSplit(float wealthSplit): void |
| `shortfall` | `float` | Required | In case of a shortfall in initial wealth, this field denotes the shortfall amount (negative) related to the minimum initial wealth needed. Set to 0 when there is no shortfall. | getShortfall(): float | setShortfall(float shortfall): void |
| `fundedStatus` | `string` | Required | Displays the status of the goal if it’s funded or not. | getFundedStatus(): string | setFundedStatus(string fundedStatus): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoalResponseItemBuilder;
use GoeapiLib\ApiHelper;

$goalResponseItem = GoalResponseItemBuilder::init(
    'Goal1',
    'Saving',
    141412,
    1114000,
    1038906,
    -75094,
    'Underfunded'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

