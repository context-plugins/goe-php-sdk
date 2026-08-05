
# Ews Goal Response Item

*This model accepts additional fields of type array.*

## Structure

`EwsGoalResponseItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalId` | `string` | Required | Goal identifier | getGoalId(): string | setGoalId(string goalId): void |
| `currentWealth` | `float` | Required | Current allocated wealth for this goal. | getCurrentWealth(): float | setCurrentWealth(float currentWealth): void |
| `infusions` | [`EwsSeriesValue[]`](../../doc/models/ews-series-value.md) | Required | Cashflow timeline for this goal. | getInfusions(): array | setInfusions(array infusions): void |
| `goalPriorityOrder` | `int` | Required | Outputs the priority of the goal as inputted by the user or calculated by the algorithm.<br><br>**Constraints**: `>= 0` | getGoalPriorityOrder(): int | setGoalPriorityOrder(int goalPriorityOrder): void |
| `goalAmount` | `float` | Required | This is the bequestAmount + goalAmount(only if they lie on the cashflowDate).<br><br>**Constraints**: `>= 0` | getGoalAmount(): float | setGoalAmount(float goalAmount): void |
| `fundedStatus` | [`string(Fundedstatus)`](../../doc/models/fundedstatus.md) | Required | Funding status of the goal | getFundedStatus(): string | setFundedStatus(string fundedStatus): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EwsGoalResponseItemBuilder;
use GoeapiLib\Models\Builders\EwsSeriesValueBuilder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Fundedstatus;

$ewsGoalResponseItem = EwsGoalResponseItemBuilder::init(
    'goalId4',
    86.9,
    [
        EwsSeriesValueBuilder::init(
            7.58
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    182,
    193.72,
    Fundedstatus::FUNDED
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

