
# Goals Response

*This model accepts additional fields of type array.*

## Structure

`GoalsResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalId` | `string` | Required | Unique identifier as presented in the request payload. | getGoalId(): string | setGoalId(string goalId): void |
| `goalAmt` | `float[]` | Required | Original withdrawals associated with goals - as defined by a participant. | getGoalAmt(): array | setGoalAmt(array goalAmt): void |
| `startDate` | `string` | Required | Start date of a goal – as specified in the request payload. Valid Date Format: DD-MM-YYYY. | getStartDate(): string | setStartDate(string startDate): void |
| `endDate` | `string` | Required | End date of a goal – as specified in the request payload. Valid Date Format: DD-MM-YYYY. | getEndDate(): string | setEndDate(string endDate): void |
| `modifiedGoalAmt` | `float[]` | Required | Withdrawals modified i.e., reduced – based on the modification logic. | getModifiedGoalAmt(): array | setModifiedGoalAmt(array modifiedGoalAmt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoalsResponseBuilder;
use GoeapiLib\ApiHelper;

$goalsResponse = GoalsResponseBuilder::init(
    'Goal2',
    [
        179.05
    ],
    '01-12-2023',
    '30-11-2025',
    [
        72.68,
        72.69
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

