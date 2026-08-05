
# Upa Goal Response

*This model accepts additional fields of type array.*

## Structure

`UpaGoalResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalId` | `string` | Required | Goal identifier for individual goal. | getGoalId(): string | setGoalId(string goalId): void |
| `goalAmt` | `float[]` | Required | Accumulation only Goals: Target wealth value associated with the goal at end of goal tenure.             Accumulation & Decumulation, and decumulation/income goals: Goal value (withdrawal)                 each year during decumulation period.<br><br>**Constraints**: `>= 0` | getGoalAmt(): array | setGoalAmt(array goalAmt): void |
| `startDate` | `string` | Required | Accumulation Goals: Beginning date of the goal - this is typically the date of initial             investment for accumulation goals.<br> Accumulation & Decumulation, and decumulation/income goals:                 Date when the first withdrawal/income starts. | getStartDate(): string | setStartDate(string startDate): void |
| `endDate` | `string` | Required | Accumulation Goals: End date of the goal - when a lumpsum is due. <br> Accumulation & Decumulation, and decumulation/income goals: Date of last withdrawal. | getEndDate(): string | setEndDate(string endDate): void |
| `priority` | [`string(Priority3)`](../../doc/models/priority-3.md) | Required | Goal priority. | getPriority(): string | setPriority(string priority): void |
| `modifiedGoalAmt` | `float[]` | Required | Modified goal. | getModifiedGoalAmt(): array | setModifiedGoalAmt(array modifiedGoalAmt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\UpaGoalResponseBuilder;
use GoeapiLib\Models\Priority3;
use GoeapiLib\ApiHelper;

$upaGoalResponse = UpaGoalResponseBuilder::init(
    'Goal1',
    [
        217.51,
        217.52,
        217.53
    ],
    '01-01-2021',
    '01-01-2031',
    Priority3::DREAM,
    [
        111.14
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

