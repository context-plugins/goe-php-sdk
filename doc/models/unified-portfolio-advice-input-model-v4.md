
# Unified Portfolio Advice Input Model V4

*This model accepts additional fields of type array.*

## Structure

`UnifiedPortfolioAdviceInputModelV4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isNewGoalPriority` | `bool` | Required | If the investor/end user changes the priority of any of the goals within the plan,             in between the re-allocation dates, this should be set to ‘true’.             For new plans, this needs to be ‘true’. | getIsNewGoalPriority(): bool | setIsNewGoalPriority(bool isNewGoalPriority): void |
| `isNewRiskProfile` | `bool` | Required | If the risk profile of the investor/end user  has changed, this should be set to ‘true’.                      For new plans, this needs to be set to ‘true’. | getIsNewRiskProfile(): bool | setIsNewRiskProfile(bool isNewRiskProfile): void |
| `isNewInvestmentTenure` | `bool` | Required | If the investor/end user changes the goal investment tenure of any of the goals within the plan,                      in between re-allocation dates, this should be set to ‘true’.For new plans, this needs to be ‘true’. | getIsNewInvestmentTenure(): bool | setIsNewInvestmentTenure(bool isNewInvestmentTenure): void |
| `isNewGoal` | `bool` | Required | If the investor/end user changes the goal amount in between the re-allocation dates,              this is set to ‘true’. For retirement scenarios, this would be a change in the retirement income goal,                  while for a capital accumulation goal, this would be a change in the lump sum accumulation target.                      For new plans, this needs to be set to ‘true’. | getIsNewGoal(): bool | setIsNewGoal(bool isNewGoal): void |
| `cashflowDate` | `?string` | Optional | Cashflow date of the plan - this is typically the date (year is ignored) on which infusions/withdrawals would happen for the goals.                                                                 Format is "dd-mm-yyyy".                                                                 If the cashflowDate parameter is set to null, the algorithm would consider the first reallocation date as the cashflow date. | getCashflowDate(): ?string | setCashflowDate(?string cashflowDate): void |
| `getPath` | `bool` | Required | Show portfolio path, wealth path and wealth node path over time. If getPath parameter is set to true, the paths would be returned in the response payload. | getGetPath(): bool | setGetPath(bool getPath): void |
| `reallocationFreq` | [`string(ReallocationFreq2)`](../../doc/models/reallocation-freq-2.md) | Required | Describes the frequency of re-allocation. If set to 'yearly',             GOE would assume the re-allocation to happen once a year.                Response parameters such as portfolio path and wealth path would have one value each year. | getReallocationFreq(): string | setReallocationFreq(string reallocationFreq): void |
| `initialInvestment` | `float` | Required | Defines the lump sum initial welath of the plan.<br><br>**Constraints**: `>= 0` | getInitialInvestment(): float | setInitialInvestment(float initialInvestment): void |
| `currentWealth` | `?float` | Required | Current wealth of the plan/combined goal when the GOE is being called or executed At the time of initial onboarding, currentWealth is null. On subsequent dates, currentWealth would be the portfolio account value at the time. | getCurrentWealth(): ?float | setCurrentWealth(?float currentWealth): void |
| `currentPortfolioId` | `?int` | Required | Current portfolio index that the combined plan is allocated to; if algo is getting executed for the first time (onboarding call), it should be null.        For cases where updated probability is needed in between the scheduled re-allocation dates, this parameter should be set to the portfolio index the investor is assigned to. | getCurrentPortfolioId(): ?int | setCurrentPortfolioId(?int currentPortfolioId): void |
| `infusions` | `float[]` | Required | Net cash flow array for the plan/combined goal. Positive in the case of infusions; negative in             case of withdrawals; zero in case of no cashflows; frequency depends on ‘infusionType’.            For subsequent calls, the infusions array needs to be adjusted based on the time that has elapsed. | getInfusions(): array | setInfusions(array infusions): void |
| `riskProfile` | [`string(RiskProfile6)`](../../doc/models/risk-profile-6.md) | Required | Defines the user’s risk profile. Note that Risk Profiles are mapped to portfolio access. For example, a Conservative investor has access to portfolios 1-8 (or 50% Equity) while an Aggressive investor has access to all 16 portfolios (up to 90% Equity).             On a default basis, GOE is configured for three Risk Profile levels, but it can be customized for up to five levels. | getRiskProfile(): string | setRiskProfile(string riskProfile): void |
| `infusionType` | [`string(Infusiontype5)`](../../doc/models/infusiontype-5.md) | Required | Indicates the frequency of cash flows – Determines the cash flow array corresponding to the ‘infusions’ parameter. | getInfusionType(): string | setInfusionType(string infusionType): void |
| `currDate` | `?string` | Optional | This is an optional parameter that can be used to simulate the current date being the specified value. <br>                                                     GOE will process the request as if you are making the API call on the specified date. If not passed, the current system date will be used as the current date.<br><br>**Default**: `'System Date'` | getCurrDate(): ?string | setCurrDate(?string currDate): void |
| `goalProfileList` | [`GoalProfile[]`](../../doc/models/goal-profile.md) | Required | A list containing parameters for different goals. Each goal in the list would have a goal ID,              goal amount, start date, end date, and priority.For subsequent calls,                 the goalProfileList needs to be updated based on the time that has elapsed. If a goal has expired, then it needs to be removed from the goalProfileList. | getGoalProfileList(): array | setGoalProfileList(array goalProfileList): void |
| `planId` | `?string` | Optional | Plan ID of the participant. | getPlanId(): ?string | setPlanId(?string planId): void |
| `participantId` | `?string` | Optional | ID of the participant. | getParticipantId(): ?string | setParticipantId(?string participantId): void |
| `sourceId` | `?string` | Optional | Source ID of the plan | getSourceId(): ?string | setSourceId(?string sourceId): void |
| `reallocate` | `?bool` | Optional | If the client wants GOE to reallocate between the scheduled re-allocation dates, this should be set to ‘true’.<br><br>**Default**: `false` | getReallocate(): ?bool | setReallocate(?bool reallocate): void |
| `calibrateGoalRec` | `?bool` | Optional | If the client wants GOE to reallocate between the scheduled re-allocation dates, this should be set to ‘true’.            Setting this parameter to true will ensure that GOE runs a calibration logic for the recommendations so                 that incorporating the recommendations would result in reaching the goal probability target (for example, 85% for a Need priority).<br><br>**Default**: `false` | getCalibrateGoalRec(): ?bool | setCalibrateGoalRec(?bool calibrateGoalRec): void |
| `assetsHeldAway` | [`?(FixedAsset[])`](../../doc/models/fixed-asset.md) | Optional | Array of AHA objects- Only available through certain modes on Admin Portal. | getAssetsHeldAway(): ?array | setAssetsHeldAway(?array assetsHeldAway): void |
| `wealthPathProbabilities` | `?(float[])` | Optional | This is an optional input parameter. If this input is passed, instead of one wealth path, <br>         the GOE output will have 3 wealth paths –one path at the goal priority probability level and <br>             one path for each of the 2 probability values passed in this input array. | getWealthPathProbabilities(): ?array | setWealthPathProbabilities(?array wealthPathProbabilities): void |
| `fixedAssets` | [`?(AssetsHeldAwayInfo[])`](../../doc/models/assets-held-away-info.md) | Optional | Array of fixed asset objects- Only available through certain modes on Admin Portal. | getFixedAssets(): ?array | setFixedAssets(?array fixedAssets): void |
| `policy` | [`?(PolicyDetails[])`](../../doc/models/policy-details.md) | Optional | Contains details about the policy validation associated with the Platform Partner. In this example,             the array includes participantType and callType, however, the dictionary is open and Platform Partners are able to send other fields to define their respective API Policy. | getPolicy(): ?array | setPolicy(?array policy): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\UnifiedPortfolioAdviceInputModelV4Builder;
use GoeapiLib\Models\ReallocationFreq2;
use GoeapiLib\Models\RiskProfile6;
use GoeapiLib\Models\Infusiontype5;
use GoeapiLib\Models\Builders\GoalProfileBuilder;
use GoeapiLib\Models\Priority;
use GoeapiLib\Models\Scenariotype2;
use GoeapiLib\ApiHelper;

$unifiedPortfolioAdviceInputModelV4 = UnifiedPortfolioAdviceInputModelV4Builder::init(
    true,
    true,
    true,
    true,
    true,
    ReallocationFreq2::YEARLY,
    86000,
    [
        0,
        4000,
        4000,
        4000,
        4000,
        4000,
        4000,
        4000,
        4000,
        4000,
        -21000,
        -19000,
        -75000,
        -23000,
        -23000,
        -23000
    ],
    RiskProfile6::AGGRESSIVE,
    Infusiontype5::YEARLY,
    [
        GoalProfileBuilder::init(
            'Goal1',
            [
                25000
            ],
            '01-01-2021',
            '01-01-2031',
            Priority::NEED,
            Scenariotype2::REGULAR
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        GoalProfileBuilder::init(
            'Goal2',
            [
                52000
            ],
            '01-01-2021',
            '01-01-2033',
            Priority::NEED,
            Scenariotype2::REGULAR
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        GoalProfileBuilder::init(
            'Goal3',
            [
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000,
                2000
            ],
            '01-01-2022',
            '01-01-2036',
            Priority::NEED,
            Scenariotype2::RETIREMENT
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        GoalProfileBuilder::init(
            'Goal4',
            [
                21000,
                21000,
                21000,
                21000,
                21000
            ],
            '01-01-2032',
            '01-01-2036',
            Priority::NEED,
            Scenariotype2::RETIREMENT
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->cashflowDate('01-01-2021')
    ->currentWealth(null)
    ->currentPortfolioId(null)
    ->currDate('04-01-2021')
    ->planId('planID6')
    ->participantId('participantID8')
    ->sourceId('sourceID6')
    ->calibrateGoalRec(true)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

