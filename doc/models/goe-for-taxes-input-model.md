
# Goe for Taxes Input Model

*This model accepts additional fields of type array.*

## Structure

`GoeForTaxesInputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `reallocate` | `bool` | Required | If the client wants GOE to reallocate between the scheduled re-allocation dates, this should be set to ‘true’. | getReallocate(): bool | setReallocate(bool reallocate): void |
| `isNewRiskProfile` | `bool` | Required | If the risk profile of the investor has changed, this is set to ‘true’.                                                 For first time calls to GOE, this needs to be set to ‘true’. | getIsNewRiskProfile(): bool | setIsNewRiskProfile(bool isNewRiskProfile): void |
| `isNewInvestmentTenure` | `bool` | Required | If investor/end user changes the goal investment tenure after onboarding and before the next immediate re-allocation date,                                     this is set to ‘true’. For first time calls to GOE, this needs to be set to ‘true’. | getIsNewInvestmentTenure(): bool | setIsNewInvestmentTenure(bool isNewInvestmentTenure): void |
| `isNewGoalPriority` | `bool` | Required | If investor/end user changes the goal priority of any of the goals within the plan, in between the re-allocation dates, this is set to ‘true’.                                     For new plans, this needs to be ‘true’. | getIsNewGoalPriority(): bool | setIsNewGoalPriority(bool isNewGoalPriority): void |
| `isNearTermVolatility` | `?bool` | Optional | When the near-term volatility indicator flashes, this is set to ‘true’. Currently under development,                                                 shold be set to ‘false’.<br><br>**Default**: `false` | getIsNearTermVolatility(): ?bool | setIsNearTermVolatility(?bool isNearTermVolatility): void |
| `isNewGoal` | `bool` | Required | If the end user changes the goal amount / infusions / withdrawals, in between the re-allocation dates,                     this is set to ‘true’. For retirement scenarios, this would be a change in retirement income goal,                     while for a capital accumulation goal, this would be a change in the lumpsum accumulation target.                     For first time calls to GOE, this needs to be set to ‘true’. | getIsNewGoal(): bool | setIsNewGoal(bool isNewGoal): void |
| `getPath` | `bool` | Required | Shows the forward-looking portfolio path over time. | getGetPath(): bool | setGetPath(bool getPath): void |
| `reallocationFreq` | `string` | Required, Constant | Describes the frequency of re-allocation.<br><br>**Value**: `'yearly'` | getReallocationFreq(): string | setReallocationFreq(string reallocationFreq): void |
| `currentPortfolioId` | `?int` | Required | Displays the current portfolio index that the goal is allocated to;                         if GOE is getting executed for the first time, it should be null. | getCurrentPortfolioId(): ?int | setCurrentPortfolioId(?int currentPortfolioId): void |
| `currDate` | `?string` | Optional | This is an optional parameter that can be used to simulate the current date to be the specified value.                         GOE will process the request as if you are making the API call on the specified date. If not passed,                             the current system date will be used as the current date. Valid input format is date – ‘dd-mm-yyyy’ | getCurrDate(): ?string | setCurrDate(?string currDate): void |
| `riskProfile` | [`string(RiskProfile2)`](../../doc/models/risk-profile-2.md) | Required | Defines the user’s risk profile. Note that Risk Profiles are mapped to portfolio access.             For example, a Conservative investor has access to portfolios 1-8 (or 50% Equity) while an Aggressive             investor has access to all 16 portfolios (up to 90% Equity). This is configurable. | getRiskProfile(): string | setRiskProfile(string riskProfile): void |
| `computeSocialSecurity` | `?bool` | Optional | When set to true computes the social security.                 Mandatory fields (part of memberList) needed for social security are: “DOB”, “currentSalary”, “socialSecurityStartAge”<br><br>**Default**: `false` | getComputeSocialSecurity(): ?bool | setComputeSocialSecurity(?bool computeSocialSecurity): void |
| `useSocialSecurityForGoals` | `?bool` | Optional | When set to “true” uses Social Security to meet the withdrawals.             If set to “false”, and when 'computeSocialSecurity' is set as 'true' - only computes the Social Security but does not use it to fulfil the goals.             In cases social security (post-tax) is greater than the withdrawal amount, the social security is collected into the taxable accounts.             If set to “true”, a taxable account must be present. This is because there can be instances where there are no goals in a given year but an incoming social security infusion.             This infusion can only go into a taxable account.<br><br>**Default**: `false` | getUseSocialSecurityForGoals(): ?bool | setUseSocialSecurityForGoals(?bool useSocialSecurityForGoals): void |
| `cashflowDate` | `?string` | Optional | Cashflow date of the goal - this is the date (year is ignored) on which             infusions/withdrawals would be realized for the goal. This parameter is optional.                 If not passed or value is null, the algorithm would consider the first reallocation date as the cashflow date.                     Scheduled cashflows should be planned for a date prior to the 29th of any month. | getCashflowDate(): ?string | setCashflowDate(?string cashflowDate): void |
| `infusionType` | [`string(InfusionType2)`](../../doc/models/infusion-type-2.md) | Required | Defines if the infusions are at the yearly level or monthly level. | getInfusionType(): string | setInfusionType(string infusionType): void |
| `colaRate` | `?float` | Optional | Defines the Cost-of-Living Adjustment to be used for Social Security amount computations.<br><br>**Default**: `0` | getColaRate(): ?float | setColaRate(?float colaRate): void |
| `taxRates` | [`TaxRatesDic2`](../../doc/models/tax-rates-dic-2.md) | Required | Consists of tax rates applicable pre & post-retirement for the entire household | getTaxRates(): TaxRatesDic2 | setTaxRates(TaxRatesDic2 taxRates): void |
| `household` | [`HouseholdGoeForTaxesObj2`](../../doc/models/household-goe-for-taxes-obj-2.md) | Required | contains all information about all the participants. | getHousehold(): HouseholdGoeForTaxesObj2 | setHousehold(HouseholdGoeForTaxesObj2 household): void |
| `accounts` | [`GoeToAccountAttr[]`](../../doc/models/goe-to-account-attr.md) | Required | Details of different accounts associated with unique memberID in the household.  <br>                    Note:  <br>                    A single account can be associated with multiple members within the household.                     This would generally be the case with joint taxable accounts. | getAccounts(): array | setAccounts(array accounts): void |
| `goalProfileList` | [`GoalProfileGoeForTaxesAttr[]`](../../doc/models/goal-profile-goe-for-taxes-attr.md) | Required | Details related to the withdrawals associated with the plan where a plan is defined as a collection of goals. | getGoalProfileList(): array | setGoalProfileList(array goalProfileList): void |
| `policy` | [`?(PolicyDetails[])`](../../doc/models/policy-details.md) | Optional | Contains details about the policy validation associated with the Platform Partner. In this example,             the array includes participantType and callType, however, the dictionary is open and Platform Partners are able to send other fields to define their respective API Policy. | getPolicy(): ?array | setPolicy(?array policy): void |
| `accountHeldAway` | `?bool` | Optional | To be set to True if the account is a held away account | getAccountHeldAway(): ?bool | setAccountHeldAway(?bool accountHeldAway): void |
| `meanReturn` | `?float` | Optional | Mean return value for the AHA account. Can be set to null or ignored if ‘accountHeldAway’ is set to False | getMeanReturn(): ?float | setMeanReturn(?float meanReturn): void |
| `standardDeviation` | `?float` | Optional | Standard deviation for the AHA account. Can be set to null or ignored if ‘accountHeldAway’ is set to False | getStandardDeviation(): ?float | setStandardDeviation(?float standardDeviation): void |
| `equityAllocation` | `?float` | Optional | The Equity '%' for the AHA account. If this value is provided, the mean and standard deviation is mapped to the GOE managed portfolios. Can be set to null or ignored if ‘accountHeldAway’ is set to False. | getEquityAllocation(): ?float | setEquityAllocation(?float equityAllocation): void |
| `lockExpiryDate` | `?string` | Optional | The AHA account is considered locked and unavailable for withdrawals till this date. Note that however contributions and RMDs will always be processed. Can be set to null or ignored if ‘accountHeldAway’ is set to False. | getLockExpiryDate(): ?string | setLockExpiryDate(?string lockExpiryDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoeForTaxesInputModelBuilder;
use GoeapiLib\Models\RiskProfile2;
use GoeapiLib\Models\InfusionType2;
use GoeapiLib\Models\Builders\TaxRatesDic2Builder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\HouseholdGoeForTaxesObj2Builder;
use GoeapiLib\Models\Builders\MemberGoeForTaxesObjBuilder;
use GoeapiLib\Models\MemberType;
use GoeapiLib\Models\Builders\GoeToAccountAttrBuilder;
use GoeapiLib\Models\Builders\GoeToCategoryBuilder;
use GoeapiLib\Models\Builders\GoeToCashflowDetails2Builder;
use GoeapiLib\Models\Builders\GoalProfileGoeForTaxesAttrBuilder;
use GoeapiLib\Models\Priority1;

$goeForTaxesInputModel = GoeForTaxesInputModelBuilder::init(
    false,
    false,
    false,
    false,
    false,
    true,
    RiskProfile2::AGGRESSIVE,
    InfusionType2::YEARLY,
    TaxRatesDic2Builder::init(
        0.15,
        0.1,
        0.15,
        0.2
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    HouseholdGoeForTaxesObj2Builder::init(
        '1',
        [
            MemberGoeForTaxesObjBuilder::init(
                MemberType::PRIMARY,
                'eff63fdb-1ed8-41be-a0f8-7788fdac728c',
                '02-1959',
                66,
                93,
                400,
                65
            )
                ->tdaBalanceForRmd(74.16)
                ->rmdUtilized(37.72)
                ->existingMonthlySocialSecurityAmount(10)
                ->additionalProperty('lifeExpectancy', ApiHelper::deserialize('93'))
                ->build()
        ]
    )
        ->stateOfResidence('KS')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    [
        GoeToAccountAttrBuilder::init(
            'dbcd5e3d-55fb-45f6-a654-d720f056a071',
            'D',
            [
                'eff63fdb-1ed8-41be-a0f8-7788fdac728c'
            ],
            2,
            [
                GoeToCategoryBuilder::init(
                    'CASH',
                    '10',
                    1,
                    2,
                    2
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ],
            GoeToCashflowDetails2Builder::init(
                '02-05-2025',
                '02-05-2051'
            )
                ->cashflowAmt(
                    [
                        2500,
                        2575,
                        2652,
                        2732,
                        2814,
                        2898,
                        2985,
                        3075,
                        3167,
                        3262,
                        3360,
                        3461,
                        3564,
                        3671,
                        3781,
                        3895,
                        4012,
                        4132,
                        4256,
                        4384,
                        4515,
                        4651,
                        4790,
                        4934,
                        5082,
                        5234,
                        5391
                    ]
                )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        )
            ->accountType('IRA')
            ->additionalProperty('accountHeldAway', ApiHelper::deserialize('false'))
            ->additionalProperty('lockExpiry', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->additionalProperty('meanReturn', ApiHelper::deserialize('0.03'))
            ->additionalProperty('standardDeviation', ApiHelper::deserialize('0.04'))
            ->build()
    ],
    [
        GoalProfileGoeForTaxesAttrBuilder::init(
            '39623865346539642d366234362d343639362d393332332d356134356563653030336130',
            '02-05-2052',
            '02-05-2052',
            Priority1::NEED,
            'non-education',
            [
                666
            ],
            'retirement'
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->isNearTermVolatility(false)
    ->currentPortfolioId(null)
    ->currDate('02-05-2025')
    ->computeSocialSecurity(false)
    ->useSocialSecurityForGoals(true)
    ->cashflowDate('02-05-2025')
    ->colaRate(0.03)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

