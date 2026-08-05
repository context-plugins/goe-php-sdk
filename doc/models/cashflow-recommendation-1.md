
# Cashflow Recommendation 1

Cashflow recommendation is at the plan level.Note: -               Empty in case plan meets the target probability.

*This model accepts additional fields of type array.*

## Structure

`CashflowRecommendation1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `cashFlowMonthly` | `float` | Required | Suggested monthly cashflow amount that aims to improve the plan probability to meet the target probability.                Note: - Empty in case of yearly infusions. | getCashFlowMonthly(): float | setCashFlowMonthly(float cashFlowMonthly): void |
| `cashFlowYearly` | `float` | Required | Suggested yearly cashflow amount that aims to improve the plan probability to meet the target probability.            Note: - Empty in case of monthly infusions. | getCashFlowYearly(): float | setCashFlowYearly(float cashFlowYearly): void |
| `startDate` | `string` | Required | Suggested start date of the cashflows considering cashflow recommendation. | getStartDate(): string | setStartDate(string startDate): void |
| `endDate` | `string` | Required | Suggested end date of the cashflows considering cashflow recommendation. | getEndDate(): string | setEndDate(string endDate): void |
| `newPlanProb` | `float` | Required | New plan probability as per the suggested tenure recommendation. | getNewPlanProb(): float | setNewPlanProb(float newPlanProb): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\CashflowRecommendation1Builder;
use GoeapiLib\ApiHelper;

$cashflowRecommendation1 = CashflowRecommendation1Builder::init(
    0.0,
    2503,
    '01-01-2022',
    '01-01-2036',
    0.85
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

