
# Ews Goal Profile

*This model accepts additional fields of type array.*

## Structure

`EwsGoalProfile`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalProfileList` | [`EwsGoalProfileItem[]`](../../doc/models/ews-goal-profile-item.md) | Required | List containing the details of all goals for the investor. | getGoalProfileList(): array | setGoalProfileList(array goalProfileList): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EwsGoalProfileBuilder;
use GoeapiLib\Models\Builders\EwsGoalProfileItemBuilder;
use GoeapiLib\Models\Goalpriority;
use GoeapiLib\Models\Scenariotype;
use GoeapiLib\Models\Goalfrequency;
use GoeapiLib\ApiHelper;

$ewsGoalProfile = EwsGoalProfileBuilder::init(
    [
        EwsGoalProfileItemBuilder::init(
            79.94,
            'goalStartDate6',
            'goalEndDate6',
            'goalId2',
            Goalpriority::DESIRE,
            Scenariotype::REGULAR,
            Goalfrequency::MONTHLY
        )
            ->bequestAmount(0)
            ->goalName('goalName4')
            ->goalType('goalType6')
            ->goalRank(32)
            ->currentPortfolioId(228)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

