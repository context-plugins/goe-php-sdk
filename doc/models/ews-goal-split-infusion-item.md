
# Ews Goal Split Infusion Item

*This model accepts additional fields of type array.*

## Structure

`EwsGoalSplitInfusionItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalId` | `string` | Required | Goal receiving infusions | getGoalId(): string | setGoalId(string goalId): void |
| `cashflow` | [`EwsSeriesValue[]`](../../doc/models/ews-series-value.md) | Required | Timeline of infusions to this goal | getCashflow(): array | setCashflow(array cashflow): void |
| `firstContributionDate` | `?string` | Required | Date of first contribution | getFirstContributionDate(): ?string | setFirstContributionDate(?string firstContributionDate): void |
| `firstContributionAmount` | `?int` | Required | Value at the date of first contribution | getFirstContributionAmount(): ?int | setFirstContributionAmount(?int firstContributionAmount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EwsGoalSplitInfusionItemBuilder;
use GoeapiLib\Models\Builders\EwsSeriesValueBuilder;
use GoeapiLib\ApiHelper;

$ewsGoalSplitInfusionItem = EwsGoalSplitInfusionItemBuilder::init(
    'goalId2',
    [
        EwsSeriesValueBuilder::init(
            150.28
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->firstContributionDate('firstContributionDate4')
    ->firstContributionAmount(24)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

