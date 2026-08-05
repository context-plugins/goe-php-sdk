
# Goe Simulation Engine Input Model

*This model accepts additional fields of type array.*

## Structure

`GoeSimulationEngineInputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `reallocate` | `bool` | Required | Set as “true” when a newportfolio is needed. | getReallocate(): bool | setReallocate(bool reallocate): void |
| `isNewGoalPriority` | `?bool` | Optional | If investor/end user changes the goal priority of any of the goals within the plan, in between the re-allocation dates, this is set to ‘true’. <br>                                     For new plans, this needs to be ‘true’. | getIsNewGoalPriority(): ?bool | setIsNewGoalPriority(?bool isNewGoalPriority): void |
| `reallocationFreq` | `string` | Required, Constant | Describes the frequency of re-allocation.<br><br>**Value**: `'yearly'` | getReallocationFreq(): string | setReallocationFreq(string reallocationFreq): void |
| `currentPortfolioId` | `?int` | Required | Displays the current portfolio assigned to a user. For the firsttime user, this should be set as “null”. | getCurrentPortfolioId(): ?int | setCurrentPortfolioId(?int currentPortfolioId): void |
| `currDate` | `?string` | Optional | The date on which GOE-SOFT call is made.<br>             Valid input format is date –‘dd-mm-yyyy’. | getCurrDate(): ?string | setCurrDate(?string currDate): void |
| `riskProfile` | [`string(RiskProfile3)`](../../doc/models/risk-profile-3.md) | Required | Defines the user’s risk profile, which is mapped to one or more portfolios.This is customizable. | getRiskProfile(): string | setRiskProfile(string riskProfile): void |
| `computeSocialSecurity` | `?bool` | Optional | When set to true computes the social security.                 Mandatory fields (part of memberList) needed for social security are: “DOB”, “currentSalary”, “socialSecurityStartAge”<br><br>**Default**: `false` | getComputeSocialSecurity(): ?bool | setComputeSocialSecurity(?bool computeSocialSecurity): void |
| `useSocialSecurityForGoals` | `?bool` | Optional | When set to “true” uses Social Security to meet the withdrawals.             If set to “false”, and when 'computeSocialSecurity' is set as 'true' - only computes the Social Security but does not use it to fulfil the goals.             In cases social security (post-tax) is greater than the withdrawal amount, the social security is collected into the taxable accounts.             If no taxable accounts are present, SocialSecurity left – after meeting the goals – is ignored.<br><br>**Default**: `false` | getUseSocialSecurityForGoals(): ?bool | setUseSocialSecurityForGoals(?bool useSocialSecurityForGoals): void |
| `cashflowDate` | `?string` | Optional | Cashflow date of the goal - this is the date (year is ignored) on which infusions/withdrawals would be realized for the goal.             This parameter is optional.  If not passed or value is null,             the algorithm would consider the first reallocation date as the cashflow date. | getCashflowDate(): ?string | setCashflowDate(?string cashflowDate): void |
| `isNewRiskProfile` | `bool` | Required | If the risk profile of the investor has changed, this is set to ‘true’.                                                 For first time calls to GOE, this needs to be set to ‘true’. | getIsNewRiskProfile(): bool | setIsNewRiskProfile(bool isNewRiskProfile): void |
| `isNewInvestmentTenure` | `?bool` | Optional | If investor/end user changes the goal investment tenure after onboarding and before the next immediate re-allocation date,                                     this is set to ‘true’. For first time calls to GOE, this needs to be set to ‘true’. | getIsNewInvestmentTenure(): ?bool | setIsNewInvestmentTenure(?bool isNewInvestmentTenure): void |
| `isNewGoal` | `?bool` | Optional | If the end user changes the goal amount / infusions / withdrawals, in between the re-allocation dates,                     this is set to ‘true’. For retirement scenarios, this would be a change in retirement income goal,                     while for a capital accumulation goal, this would be a change in the lumpsum accumulation target.                     For first time calls to GOE, this needs to be set to ‘true’. | getIsNewGoal(): ?bool | setIsNewGoal(?bool isNewGoal): void |
| `infusionType` | [`string(InfusionType2)`](../../doc/models/infusion-type-2.md) | Required | Defines if the infusions are at the yearly level or monthly level. | getInfusionType(): string | setInfusionType(string infusionType): void |
| `colaRate` | `?float` | Optional | Defines the Cost-of-Living Adjustment to be used for Social Security amount computations.             When passed as “null”, this is assumed to be 0%.<br><br>**Default**: `0` | getColaRate(): ?float | setColaRate(?float colaRate): void |
| `taxRates` | [`TaxRates2`](../../doc/models/tax-rates-2.md) | Required | Consists of tax rates applicable pre & post-retirement. | getTaxRates(): TaxRates2 | setTaxRates(TaxRates2 taxRates): void |
| `household` | [`Household2`](../../doc/models/household-2.md) | Required | contains all information about all the participants within the household.                         For MVP, only a single member is allowed. | getHousehold(): Household2 | setHousehold(Household2 household): void |
| `accounts` | [`Account[]`](../../doc/models/account.md) | Required | Details of different accounts associated with unique memberID in the household. | getAccounts(): array | setAccounts(array accounts): void |
| `goalProfileList` | [`GoalProfileSimulationEngine[]`](../../doc/models/goal-profile-simulation-engine.md) | Required | Details related to the withdrawals associated with the plan where a plan is defined as a collection of goals. | getGoalProfileList(): array | setGoalProfileList(array goalProfileList): void |
| `policy` | [`?(PolicyDetails[])`](../../doc/models/policy-details.md) | Optional | Contains details about the policy validation associated with the Platform Partner. In this example,             the array includes participantType and callType, however, the dictionary is open and Platform Partners are able to send other fields to define their respective API Policy. | getPolicy(): ?array | setPolicy(?array policy): void |
| `accountHeldAway` | `?bool` | Optional | To be set to True if the account is a held away account | getAccountHeldAway(): ?bool | setAccountHeldAway(?bool accountHeldAway): void |
| `meanReturn` | `?float` | Optional | Mean return value for the AHA account. Can be set to null or ignored if ‘accountHeldAway’ is set to False | getMeanReturn(): ?float | setMeanReturn(?float meanReturn): void |
| `standardDeviation` | `?float` | Optional | Standard deviation for the AHA account. Can be set to null or ignored if ‘accountHeldAway’ is set to False | getStandardDeviation(): ?float | setStandardDeviation(?float standardDeviation): void |
| `equityAllocation` | `?float` | Optional | The Equity '%' for the AHA account. If this value is provided, the mean and standard deviation is mapped to the GOE managed portfolios. Can be set to null or ignored if ‘accountHeldAway’ is set to False. | getEquityAllocation(): ?float | setEquityAllocation(?float equityAllocation): void |
| `lockExpiryDate` | `?string` | Optional | The AHA account is considered locked and unavailable for withdrawals till this date. Note that however contributions and RMDs will always be processed. Can be set to null or ignored if ‘accountHeldAway’ is set to False. | getLockExpiryDate(): ?string | setLockExpiryDate(?string lockExpiryDate): void |
| `targetPortfolio` | [`?TargetPortfolio2`](../../doc/models/target-portfolio-2.md) | Optional | Target portfolio defines the risk profile for AUA accounts in case user wants to use custom portfolio mode. | getTargetPortfolio(): ?TargetPortfolio2 | setTargetPortfolio(?TargetPortfolio2 targetPortfolio): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoeSimulationEngineInputModelBuilder;
use GoeapiLib\Models\RiskProfile3;
use GoeapiLib\Models\InfusionType2;
use GoeapiLib\Models\Builders\TaxRates2Builder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\Household2Builder;
use GoeapiLib\Models\Builders\MemberBuilder;
use GoeapiLib\Models\MemberType1;
use GoeapiLib\Models\Builders\AccountBuilder;
use GoeapiLib\Models\Builders\CategoryBuilder;
use GoeapiLib\Models\Builders\CashflowDetails2Builder;
use GoeapiLib\Models\Builders\GoalProfileSimulationEngineBuilder;
use GoeapiLib\Models\Priority2;
use GoeapiLib\Models\Builders\TargetPortfolio2Builder;

$goeSimulationEngineInputModel = GoeSimulationEngineInputModelBuilder::init(
    false,
    RiskProfile3::AGGRESSIVE,
    false,
    InfusionType2::YEARLY,
    TaxRates2Builder::init(
        0.15,
        0.1,
        0.15,
        0.2
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    Household2Builder::init(
        '1',
        [
            MemberBuilder::init(
                MemberType1::PRIMARY,
                '6c60b501-8957-4393-9323-1dbf6195a00f',
                '01-1980',
                45,
                65,
                1,
                65
            )
                ->tdaBalanceForRmd(74.16)
                ->rmdUtilized(37.72)
                ->existingMonthlySocialSecurityAmount(51)
                ->additionalProperty('lifeExpectancy', ApiHelper::deserialize('93'))
                ->build()
        ]
    )
        ->stateOfResidence('TX')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    [
        AccountBuilder::init(
            '81571',
            'T',
            [
                '6c60b501-8957-4393-9323-1dbf6195a00f'
            ],
            20000,
            [
                CategoryBuilder::init(
                    'CASH',
                    '10',
                    1,
                    20000,
                    20000
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ],
            CashflowDetails2Builder::init(
                '02-05-2025',
                '02-05-2045'
            )
                ->cashflowAmt(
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
                        0
                    ]
                )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        )
            ->accountType('accountType0')
            ->additionalProperty('accountHeldAway', ApiHelper::deserialize('false'))
            ->additionalProperty('lockExpiry', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->additionalProperty('meanReturn', ApiHelper::deserialize('0.032'))
            ->additionalProperty('standardDeviation', ApiHelper::deserialize('0.006'))
            ->build()
    ],
    [
        GoalProfileSimulationEngineBuilder::init(
            '39643636326436662d633738642d346230652d386136302d353162363338656162396366',
            '02-05-2045',
            '02-05-2073',
            Priority2::NEED,
            'non-education',
            [
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000,
                60000
            ],
            'retirement'
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->isNewGoalPriority(false)
    ->currentPortfolioId(null)
    ->currDate('02-05-2025')
    ->computeSocialSecurity(false)
    ->useSocialSecurityForGoals(true)
    ->cashflowDate('02-05-2025')
    ->isNewInvestmentTenure(false)
    ->isNewGoal(false)
    ->colaRate(0)
    ->targetPortfolio(
        TargetPortfolio2Builder::init()
            ->meanReturn(0.032)
            ->standardDeviation(0.006)
            ->build()
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

