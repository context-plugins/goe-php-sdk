
# Goe with Annuities Output Model

*This model accepts additional fields of type array.*

## Structure

`GoeWithAnnuitiesOutputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `retirementGoal` | `float` | Required | Recommended yearly retirement income goal | getRetirementGoal(): float | setRetirementGoal(float retirementGoal): void |
| `retirementGoalMin` | `float` | Required | Minimum recommended yearly retirement income goal | getRetirementGoalMin(): float | setRetirementGoalMin(float retirementGoalMin): void |
| `retirementGoalMax` | `float` | Required | Maximum recommended yearly retirement income goal | getRetirementGoalMax(): float | setRetirementGoalMax(float retirementGoalMax): void |
| `incomeFromOutsideAssets` | `float` | Required | Projected income from outside assets. | getIncomeFromOutsideAssets(): float | setIncomeFromOutsideAssets(float incomeFromOutsideAssets): void |
| `incomeFromSs` | `float` | Required | Projected Social Security income | getIncomeFromSs(): float | setIncomeFromSs(float incomeFromSs): void |
| `incomeFromOthers` | `float` | Required | Projected income from other sources. | getIncomeFromOthers(): float | setIncomeFromOthers(float incomeFromOthers): void |
| `allocationToAnnuities` | `float` | Required | Balance to be allocated to annuities. | getAllocationToAnnuities(): float | setAllocationToAnnuities(float allocationToAnnuities): void |
| `allocationToGoe` | `float` | Required | Balance to be allocated to GOE. | getAllocationToGoe(): float | setAllocationToGoe(float allocationToGoe): void |
| `recommendedPortfolioId` | `int` | Required | Recommended portfolio index for the participant. | getRecommendedPortfolioId(): int | setRecommendedPortfolioId(int recommendedPortfolioId): void |
| `retirementGoalProbability` | `float` | Required | Probability of achieving the retirement goal | getRetirementGoalProbability(): float | setRetirementGoalProbability(float retirementGoalProbability): void |
| `recommendedConsumption` | `float` | Required | Recommended yearly consumption | getRecommendedConsumption(): float | setRecommendedConsumption(float recommendedConsumption): void |
| `rmd` | `float` | Required | Recommended RMD distribution. Null before RMD start age and valid value above RMD start age. | getRmd(): float | setRmd(float rmd): void |
| `incomeFromGuaranteed` | `float` | Required | Income from other non-guaranteed sources. | getIncomeFromGuaranteed(): float | setIncomeFromGuaranteed(float incomeFromGuaranteed): void |
| `monthlyTopupAccumulation` | `float` | Required | Save more recommendation. | getMonthlyTopupAccumulation(): float | setMonthlyTopupAccumulation(float monthlyTopupAccumulation): void |
| `monthlyTopupDecumulation` | `float` | Required | Spend less recommendation. | getMonthlyTopupDecumulation(): float | setMonthlyTopupDecumulation(float monthlyTopupDecumulation): void |
| `yearlyTopupAccumulation` | `float` | Required | Save more recommendation. | getYearlyTopupAccumulation(): float | setYearlyTopupAccumulation(float yearlyTopupAccumulation): void |
| `yearlyTopupDecumulation` | `float` | Required | Spend less recommendation. | getYearlyTopupDecumulation(): float | setYearlyTopupDecumulation(float yearlyTopupDecumulation): void |
| `recommendedTenure` | `string` | Required | Retire later recommendation. | getRecommendedTenure(): string | setRecommendedTenure(string recommendedTenure): void |
| `incomeFromGoe` | `float` | Required | Projected income from GOE account. | getIncomeFromGoe(): float | setIncomeFromGoe(float incomeFromGoe): void |
| `incomeFromAnnuities` | `float` | Required | Projected income from annuities. | getIncomeFromAnnuities(): float | setIncomeFromAnnuities(float incomeFromAnnuities): void |
| `portfolioPath` | `int[]` | Required | GOE’s expected portfolio path across the goal tenure.(corresponding to the date). <br>            Note: Represents the portfolios to be allocated into at the beginning of each re-allocation date. Asset class allocations corresponding to the portfolio indexes to be shown on the front end. | getPortfolioPath(): array | setPortfolioPath(array portfolioPath): void |
| `wealthPath` | float[]\|mixed | Required | This is a container for any-of cases. | getWealthPath(): | setWealthPath( wealthPath): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoeWithAnnuitiesOutputModelBuilder;
use GoeapiLib\ApiHelper;

$goeWithAnnuitiesOutputModel = GoeWithAnnuitiesOutputModelBuilder::init(
    60000,
    50000,
    75000,
    2000,
    2000,
    10000,
    1000,
    20000,
    8,
    0.8513,
    60000,
    10000,
    2000,
    500,
    300,
    6000,
    3600,
    '67',
    10000,
    15000,
    [
        5,
        5,
        5,
        3,
        1
    ],
    [
        921537,
        942172.9,
        963270.91
    ]
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

