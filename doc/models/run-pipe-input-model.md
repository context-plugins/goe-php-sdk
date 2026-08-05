
# Run Pipe Input Model

*This model accepts additional fields of type array.*

## Structure

`RunPipeInputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isNewGoalPriority` | `bool` | Required | If investor/end user changes the goal priority in between the re-allocation dates,             this is set to ‘true’. For first time calls to GOE, this needs to be set to ‘true’. | getIsNewGoalPriority(): bool | setIsNewGoalPriority(bool isNewGoalPriority): void |
| `isNewInvestmentTenure` | `bool` | Required | If investor/end user changes the goal investment tenure after onboarding and before the next immediate re-allocation date,             this is set to ‘true’. For first time calls to GOE, this needs to be set to ‘true’. | getIsNewInvestmentTenure(): bool | setIsNewInvestmentTenure(bool isNewInvestmentTenure): void |
| `isNewRiskProfile` | `bool` | Required | If the risk profile of the investor has changed, this should be set to ‘true’.                     For first time calls to GOE, this needs to be set to ‘true’. | getIsNewRiskProfile(): bool | setIsNewRiskProfile(bool isNewRiskProfile): void |
| `isNewGoal` | `bool` | Required | If investor/end user changes the goal amount, in between the re-allocation dates, this is set to ‘true’.                     For retirement scenarios, this would be a change in retirement income goal, while for a capital accumulation goal,                     this would be a change in the lumpsum accumulation target. For first time calls to GOE, this needs to be set to ‘true’. | getIsNewGoal(): bool | setIsNewGoal(bool isNewGoal): void |
| `reallocate` | `?bool` | Optional | If the client wants GOE to reallocate between the scheduled re-allocation dates, this should be set to ‘true’.<br><br>**Default**: `false` | getReallocate(): ?bool | setReallocate(?bool reallocate): void |
| `cashflowDate` | `?string` | Optional | Cashflow date of the goal - this is the date (year is ignored) on which infusions/withdrawals                                                                 would be realized for the goal. Format is "dd-mm-yyyy"                                                                 If not passed or value is null, the algorithm would consider the first reallocation date as the cashflow date. | getCashflowDate(): ?string | setCashflowDate(?string cashflowDate): void |
| `getPath` | `bool` | Required | Show ideal portfolio path over time. If getPath parameter is set to False, the portfolio path would not be returned in the response payload | getGetPath(): bool | setGetPath(bool getPath): void |
| `reallocationFreq` | [`string(ReallocationFreq)`](../../doc/models/reallocation-freq.md) | Required | Describes the frequency of re-allocation. | getReallocationFreq(): string | setReallocationFreq(string reallocationFreq): void |
| `goalAmount` | `float` | Required | Defines the target wealth value associated with the goal at end of goal tenure.<br><br>**Constraints**: `>= 0` | getGoalAmount(): float | setGoalAmount(float goalAmount): void |
| `initialInvestment` | `float` | Required | Defines the initial investment amount to the goal.<br><br>**Constraints**: `>= 0` | getInitialInvestment(): float | setInitialInvestment(float initialInvestment): void |
| `currentWealth` | `?float` | Required | Current wealth when the GOE is being called or executed. At the time of initial onboarding, currentWealth = initialInvestment.                                                             At subsequent re-allocation dates, currentWealth would be the portfolio account value at the time. | getCurrentWealth(): ?float | setCurrentWealth(?float currentWealth): void |
| `startDate` | `string` | Required | Defines the start date of goal.Valid input format is date – ‘dd-mm-yyyy’ | getStartDate(): string | setStartDate(string startDate): void |
| `goalStartDate` | `?string` | Optional | Defines the goal's start date. Must be greater than or equal to startDate field and in DD-MM-YYYY format. Default value is Null.             Mandatory If useCapsAndFloors is True and currentAge is not present | getGoalStartDate(): ?string | setGoalStartDate(?string goalStartDate): void |
| `endDate` | `string` | Required | Defines the end date of goal.Valid input format is date – ‘dd-mm-yyyy’ | getEndDate(): string | setEndDate(string endDate): void |
| `currDate` | `?string` | Optional | This is an optional parameter that can be used to simulate the current date to be the specified value.                     GOE will process the request as if you are making the API call on the specified date.                     If not passed, the current system date will be used as the current date.                     Valid input format is date – ‘dd-mm-yyyy’. | getCurrDate(): ?string | setCurrDate(?string currDate): void |
| `goalPriority` | [`string(GoalPriority1)`](../../doc/models/goal-priority-1.md) | Required | Defines the importance a goal holds for a specific user. Order of priority is Need > Want > Wish > Dream          goalPriority can be from 1 to 4 levels. However, note that Goal priority defines the target probabilities and the loss threshold values. | getGoalPriority(): string | setGoalPriority(string goalPriority): void |
| `currentPortfolioId` | `?int` | Required | Displays the current portfolio index that the goal is allocated to;                     if GOE is getting executed for the first time, it should be null. | getCurrentPortfolioId(): ?int | setCurrentPortfolioId(?int currentPortfolioId): void |
| `infusions` | `float[]` | Required | Cash flows from the user, recurring payments yearly <br>                                                        The length for this parameter is dynamic depending on the goal tenure, start date and end date.<br>                                                        The reference will always be on the created date. So, the first infusion will be on the first day of the goal <br>                                                        followed by infusions every year/month followed by the last infusion/withdrawal on the last day of the goal.<br>                                                         The values are positive in case of infusions; negative in case of withdrawals; zero in case of no cashflows; frequency depends on ‘infusion_type’ parameter | getInfusions(): array | setInfusions(array infusions): void |
| `riskProfile` | [`string(RiskProfile5)`](../../doc/models/risk-profile-5.md) | Required | Defines the user’s risk profile – does not vary by goal for each investor.             On a default basis, GOE is configured for three Risk Profile levels, but it can be customized for up to five levels.             Note that Risk Profiles are mapped to portfolio access.This is nullable and non mandatory if useCapsAndFloors is true | getRiskProfile(): string | setRiskProfile(string riskProfile): void |
| `scenarioType` | [`string(ScenarioType4)`](../../doc/models/scenario-type-4.md) | Required | Determines the type of the scenario, the suggested portfolio and the wealth glide path is created accordingly.                     ‘regular’ for regular goals accumulation goals where cash flows are positive (contributions) and with a typical target wealth                     ‘retirement’ for scenarios where a decumulation period is included: <br>                     1. Scenarios with an accumulation period (and an initial wealth) & positive cash flows followed                     by a decumulation period with withdrawals (negative cash flows) with or without an inheritance <br>                     2. Scenarios with an initial wealth followed by a decumulation period with or without an inheritance. | getScenarioType(): string | setScenarioType(string scenarioType): void |
| `infusionType` | [`string(InfusionType1)`](../../doc/models/infusion-type-1.md) | Required | Indicates the frequency of cash flows – determines the cash flow array corresponding to the ‘infusions’ parameter. | getInfusionType(): string | setInfusionType(string infusionType): void |
| `currentAge` | `?int` | Optional | Captures the current age of the investor.             Optional Parameter. Need to be passed if useCapsAndFloors is set to True or ‘requiredDataAvailable’ is set to False. | getCurrentAge(): ?int | setCurrentAge(?int currentAge): void |
| `retirementAge` | `?int` | Optional | Captures the retirement age of the investor.                 Optional Parameter.Considered as 65 if not passed | getRetirementAge(): ?int | setRetirementAge(?int retirementAge): void |
| `riskOverride` | bool\|null | Optional | This is a container for any-of cases. | getRiskOverride(): ?bool | setRiskOverride(?bool riskOverride): void |
| `engagedParticipant` | bool\|null | Optional | This is a container for any-of cases. | getEngagedParticipant(): ?bool | setEngagedParticipant(?bool engagedParticipant): void |
| `requiredDataAvailable` | `?bool` | Optional | This indicates to GOE if all the mandatory data parameters that are required to run the GOE algorithm are available or not.          If all the mandatory fields are available, this parameter is set to true, and they need be passed to run GOE.         If all the mandatory fields are not available, this parameter is set to false, and they need not be passed to run GOE except the 'currentAge' and         the “retirementAge”; The API response body would contain only the recommended portfolio and the portfolio path, which is derived from a pre-determined glide path         based on the current age and the retirement age (this would be defaulted to 65 if not passed). All other response parameters would be null.<br><br>**Default**: `true` | getRequiredDataAvailable(): ?bool | setRequiredDataAvailable(?bool requiredDataAvailable): void |
| `wealthPathProbabilities` | float[]\|null | Optional | This is a container for any-of cases. | getWealthPathProbabilities(): ?array | setWealthPathProbabilities(?array wealthPathProbabilities): void |
| `planId` | `?string` | Optional | Plan ID of the participant. | getPlanId(): ?string | setPlanId(?string planId): void |
| `participantId` | `?string` | Optional | ID of the participant. | getParticipantId(): ?string | setParticipantId(?string participantId): void |
| `sourceId` | `?string` | Optional | Source ID of the plan | getSourceId(): ?string | setSourceId(?string sourceId): void |
| `useCapsAndFloors` | `?bool` | Optional | This is an optional parameter set as false by default. If this is passed as ‘true’ – the minimum and maximum equity allocation at any             given year would be restricted based on the number of years to goal;Either goalStartDate                 or the ‘currentAge’ is required if this is set to True. If set to true 'Risk Profile' is ignored.<br><br>**Default**: `false` | getUseCapsAndFloors(): ?bool | setUseCapsAndFloors(?bool useCapsAndFloors): void |
| `targetPortfolio` | `?int` | Optional | Defines the portfolio ID that has to be held across the entire goal horizon             during single portfolio mode i.e. buy and hold strategy. <br>             Mandatory if mode is 'single-portfolio'​ | getTargetPortfolio(): ?int | setTargetPortfolio(?int targetPortfolio): void |
| `mode` | `?string` | Optional | Determines the custom modes that can be invoked by GOE API | getMode(): ?string | setMode(?string mode): void |
| `policy` | [`?(PolicyDetails[])`](../../doc/models/policy-details.md) | Optional | Contains details about the policy validation associated with the Platform Partner. In this example,             the array includes participantType and callType, however, the dictionary is open and Platform Partners are able to send other fields to define their respective API Policy. | getPolicy(): ?array | setPolicy(?array policy): void |
| `cashflow` | [`?(CashFlowDict2[])`](../../doc/models/cash-flow-dict-2.md) | Optional | Cannot be a empty list. If defined, should have objects with below attributes. Multiple objects of each type should not be allowed. For example, you cannot allow two objects of type "GOAL". When "cashflow" is passed, "infusions" and "goalAmount" will be optional. Otherwise these two will be mandatory. The field is optional if "infusions" is provided, otherwise mandatory. | getCashflow(): ?array | setCashflow(?array cashflow): void |
| `transitionMatrixId` | `?string` | Optional | transitionMatrixID defines the ID of the transaction fee matrix that needs to be used for calculating transaction fee in the algo if transaction fee is set to true on admin portal.             When transaction fees = true on admin portal: Yes (Mandatory)             When transaction fees = false on admin portal: No (Optional, defaults to None)                 String key following a startYear_EndYear naming convention (e.g., '2025_2026' for inter-year, '2025_2025' or '2026_2026' for intra-year). | getTransitionMatrixId(): ?string | setTransitionMatrixId(?string transitionMatrixId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\RunPipeInputModelBuilder;
use GoeapiLib\Models\ReallocationFreq;
use GoeapiLib\Models\GoalPriority1;
use GoeapiLib\Models\RiskProfile5;
use GoeapiLib\Models\ScenarioType4;
use GoeapiLib\Models\InfusionType1;
use GoeapiLib\ApiHelper;

$runPipeInputModel = RunPipeInputModelBuilder::init(
    true,
    true,
    true,
    true,
    true,
    ReallocationFreq::YEARLY,
    1000000,
    250000,
    '13-01-2025',
    '10-10-2059',
    GoalPriority1::NEED,
    [
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0
    ],
    RiskProfile5::AGGRESSIVE,
    ScenarioType4::REGULAR,
    InfusionType1::YEARLY
)
    ->reallocate(true)
    ->cashflowDate('11-10-2025')
    ->currentWealth(250000)
    ->goalStartDate('goalStartDate2')
    ->currDate('13-01-2025')
    ->currentPortfolioId(null)
    ->currentAge(39)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

