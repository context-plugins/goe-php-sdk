
# Ews Account Response Item

*This model accepts additional fields of type array.*

## Structure

`EwsAccountResponseItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `investmentId` | `string` | Required | Account identifier | getInvestmentId(): string | setInvestmentId(string investmentId): void |
| `goalSplitInfusion` | [`EwsGoalSplitInfusionItem[]`](../../doc/models/ews-goal-split-infusion-item.md) | Required | Goal-wise infusion breakdown for this account | getGoalSplitInfusion(): array | setGoalSplitInfusion(array goalSplitInfusion): void |
| `goalSplitLumpsum` | [`EwsGoalSplitLumpsumItem[]`](../../doc/models/ews-goal-split-lumpsum-item.md) | Required | One-time lumpsum allocations from this account | getGoalSplitLumpsum(): array | setGoalSplitLumpsum(array goalSplitLumpsum): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EwsAccountResponseItemBuilder;
use GoeapiLib\Models\Builders\EwsGoalSplitInfusionItemBuilder;
use GoeapiLib\Models\Builders\EwsSeriesValueBuilder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\EwsGoalSplitLumpsumItemBuilder;

$ewsAccountResponseItem = EwsAccountResponseItemBuilder::init(
    'investmentId8',
    [
        EwsGoalSplitInfusionItemBuilder::init(
            'goalId8',
            [
                EwsSeriesValueBuilder::init(
                    150.28
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ]
        )
            ->firstContributionDate('firstContributionDate0')
            ->firstContributionAmount(44)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    [
        EwsGoalSplitLumpsumItemBuilder::init(
            'goalId0',
            109.98
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

