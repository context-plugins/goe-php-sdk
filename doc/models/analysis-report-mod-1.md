
# Analysis Report Mod 1

In the event the original plan doesn’t meet the desired probability (in line with the priority),                     the plan is modified by dropping less important goal – denoted by lower priority.-                     This section gives details of the GOE run for the modified plan.                     Please note that the modification of goals is driven by business logic.

*This model accepts additional fields of type array.*

## Structure

`AnalysisReportMod1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalsResponse` | [`GoalsResponse[]`](../../doc/models/goals-response.md) | Required | Details of original and modified goal | getGoalsResponse(): array | setGoalsResponse(array goalsResponse): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\AnalysisReportMod1Builder;
use GoeapiLib\Models\Builders\GoalsResponseBuilder;
use GoeapiLib\ApiHelper;

$analysisReportMod1 = AnalysisReportMod1Builder::init(
    [
        GoalsResponseBuilder::init(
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
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

