
# Goe with Annuities Input Model

*This model accepts additional fields of type array.*

## Structure

`GoeWithAnnuitiesInputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `includeAnnuities` | `bool` | Required | Flag to recommend allocation to annuities. | getIncludeAnnuities(): bool | setIncludeAnnuities(bool includeAnnuities): void |
| `annuityType` | `string` | Required, Constant | Type of annuity. [non-functional]<br><br>**Value**: `'deferred'` | getAnnuityType(): string | setAnnuityType(string annuityType): void |
| `annuityPrice` | [`?(AnnuityPrice[])`](../../doc/models/annuity-price.md) | Optional | Annuity price series         Mandatory only if includeAnnuities is true.         For a deferred annuity - complete age year rate         table to be passed covering all ages from        current age to retirement age. This rate determines the monthly payout. | getAnnuityPrice(): ?array | setAnnuityPrice(?array annuityPrice): void |
| `dateOfBirth` | `string` | Required | Participant’s date of birth.<br>            Accepts date in dd-mm-yyyy & mm-yyyy format. | getDateOfBirth(): string | setDateOfBirth(string dateOfBirth): void |
| `retirementAge` | `int` | Required | Participant’s retirement age. <br>            Accepts positive numbers only.<br><br>**Constraints**: `> 0` | getRetirementAge(): int | setRetirementAge(int retirementAge): void |
| `drawdownAge` | `int` | Required | Participant’s drawdown age. <br>            Accepts positive numbers, greater than or equal to the retirementAge.<br><br>**Constraints**: `> 0` | getDrawdownAge(): int | setDrawdownAge(int drawdownAge): void |
| `planningAge` | `int` | Required | Age of last withdrawal. <br>            Accepts positive numbers, greater than the drawdownAge.<br><br>**Constraints**: `> 0` | getPlanningAge(): int | setPlanningAge(int planningAge): void |
| `currentSalary` | `float` | Required | Participant’s current salary. <br>            Accepts positive numbers with up to 2 decimal places. Should always be passed as annual income.<br><br>**Constraints**: `>= 0` | getCurrentSalary(): float | setCurrentSalary(float currentSalary): void |
| `totalAccountBalance` | `float` | Required | Total balance in the account. <br>            Valid values: positive numbers with up to 2 decimal places.<br><br>**Constraints**: `>= 0` | getTotalAccountBalance(): float | setTotalAccountBalance(float totalAccountBalance): void |
| `periodicContributions` | `float` | Required | Periodic contribution amount.<br>            Valid values: positive numbers with up to 2 decimal places. Represented as a dollar value.<br><br>**Constraints**: `>= 0` | getPeriodicContributions(): float | setPeriodicContributions(float periodicContributions): void |
| `contributionFreq` | [`string(ContributionFreq)`](../../doc/models/contribution-freq.md) | Required | Frequency of the periodic contributions. | getContributionFreq(): string | setContributionFreq(string contributionFreq): void |
| `currentAnnuityBalance` | `?float` | Optional | Current balance of annuity assets.<br>            Valid values: positive numbers with up to 2 decimal places. <br>                 Only one of annuityBalance or annuityIncome can be sent,                     both cannot have values, one needs to be “null”.<br><br>**Constraints**: `>= 0` | getCurrentAnnuityBalance(): ?float | setCurrentAnnuityBalance(?float currentAnnuityBalance): void |
| `currentAnnuityIncome` | `?float` | Optional | Current accumulated yearly income from annuity as of the             drawdown age. <br>            Valid values: positive numbers with up to 2 decimal places. <br>                 Only one of annuityBalance or annuityIncome can be sent,                     both cannot have values, one needs to be “null”.<br><br>**Constraints**: `>= 0` | getCurrentAnnuityIncome(): ?float | setCurrentAnnuityIncome(?float currentAnnuityIncome): void |
| `retirementIncomeGoal` | `?float` | Optional | Total yearly retirement income goal for the participant.<br>            Valid values: positive numbers with up to 2 decimal places.<br><br>**Constraints**: `>= 0` | getRetirementIncomeGoal(): ?float | setRetirementIncomeGoal(?float retirementIncomeGoal): void |
| `drawdownAgeSs` | `?int` | Optional | Participant’s social security drawdown age. <br>            Valid values: positive whole numbers, greater than or equal to retirement age. | getDrawdownAgeSs(): ?int | setDrawdownAgeSs(?int drawdownAgeSs): void |
| `incomeFromSs` | `?float` | Optional | Total yearly income from the participant from social security. <br>            Valid inputs: positive numbers with up to 2 decimal places.<br><br>**Default**: `0`<br><br>**Constraints**: `>= 0` | getIncomeFromSs(): ?float | setIncomeFromSs(?float incomeFromSs): void |
| `outsideAssets` | `float` | Required | Total balance in outside assets <br>        Valid inputs: positive numbers with up to 2 decimal places.<br><br>**Constraints**: `>= 0` | getOutsideAssets(): float | setOutsideAssets(float outsideAssets): void |
| `otherIncome` | `?float` | Optional | Income from other sources. This is the sum of income from DB and             other annuities. <br>            Valid inputs: positive numbers with up to 2 decimal places.<br>                Should always be passed as annual income.<br><br>**Constraints**: `>= 0` | getOtherIncome(): ?float | setOtherIncome(?float otherIncome): void |
| `currentPortfolioId` | `?int` | Required | Current portfolio ID to which the wealth is allocated. If GOE             is being called for the first time, this should be null. [non-functional] <br>            Valid inputs: null or positive integers. | getCurrentPortfolioId(): ?int | setCurrentPortfolioId(?int currentPortfolioId): void |
| `calculateRetirementIncomeGoal` | `?bool` | Optional | Flag to ask GOE to calculate the retirement income goal | getCalculateRetirementIncomeGoal(): ?bool | setCalculateRetirementIncomeGoal(?bool calculateRetirementIncomeGoal): void |
| `currentDate` | `string` | Required | Participant’s current date. <br>            Valid input: date in dd-mm-yyyy format | getCurrentDate(): string | setCurrentDate(string currentDate): void |
| `riskProfile` | [`string(RiskProfile4)`](../../doc/models/risk-profile-4.md) | Required | Participant’s risk profile. | getRiskProfile(): string | setRiskProfile(string riskProfile): void |
| `otherGuaranteedIncome` | `float` | Required | Income from other guaranteed income sources. <br>            Valid inputs are numbers with up to 2 decimal places.<br><br>**Constraints**: `>= 0` | getOtherGuaranteedIncome(): float | setOtherGuaranteedIncome(float otherGuaranteedIncome): void |
| `reallocate` | `bool` | Required | Flag to ask GOE with Annuities to send updated portfolio advice. Sent as true when new advice is needed, else sent as false | getReallocate(): bool | setReallocate(bool reallocate): void |
| `fixedDiscretionarySplit` | `?float` | Optional | Proportion of the fixed expenses as a proportion of total goal. Valid inputs up to 4 decimal places<br><br>**Constraints**: `>= 0`, `<= 1` | getFixedDiscretionarySplit(): ?float | setFixedDiscretionarySplit(?float fixedDiscretionarySplit): void |
| `planId` | `?string` | Optional | Plan ID of the participant. | getPlanId(): ?string | setPlanId(?string planId): void |
| `participantId` | `?string` | Optional | ID of the participant. | getParticipantId(): ?string | setParticipantId(?string participantId): void |
| `policy` | [`?(PolicyDetails[])`](../../doc/models/policy-details.md) | Optional | Contains details about the policy validation associated with the Platform Partner. In this example,             the array includes participantType and callType, however, the dictionary is open and Platform Partners are able to send other fields to define their respective API Policy. | getPolicy(): ?array | setPolicy(?array policy): void |
| `userInputUpdate` | `bool` | Required | - | getUserInputUpdate(): bool | setUserInputUpdate(bool userInputUpdate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoeWithAnnuitiesInputModelBuilder;
use GoeapiLib\Models\ContributionFreq;
use GoeapiLib\Models\RiskProfile4;
use GoeapiLib\Models\Builders\AnnuityPriceBuilder;
use GoeapiLib\Models\Builders\ValueBuilder;
use GoeapiLib\ApiHelper;

$goeWithAnnuitiesInputModel = GoeWithAnnuitiesInputModelBuilder::init(
    true,
    '01-01-1981',
    61,
    66,
    82,
    350000,
    1260000,
    8750,
    ContributionFreq::MONTHLY,
    210000,
    '01-01-2024',
    RiskProfile4::AGGRESSIVE,
    100,
    false,
    false
)
    ->annuityPrice(
        [
            AnnuityPriceBuilder::init(
                43,
                [
                    ValueBuilder::init(
                        2024,
                        120
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                44,
                [
                    ValueBuilder::init(
                        2025,
                        115
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                45,
                [
                    ValueBuilder::init(
                        2026,
                        110
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                46,
                [
                    ValueBuilder::init(
                        2027,
                        105
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                47,
                [
                    ValueBuilder::init(
                        2028,
                        100
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                48,
                [
                    ValueBuilder::init(
                        2029,
                        95
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                49,
                [
                    ValueBuilder::init(
                        2030,
                        90
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                50,
                [
                    ValueBuilder::init(
                        2031,
                        85
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                51,
                [
                    ValueBuilder::init(
                        2032,
                        80
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                52,
                [
                    ValueBuilder::init(
                        2033,
                        75
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                53,
                [
                    ValueBuilder::init(
                        2034,
                        70
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                54,
                [
                    ValueBuilder::init(
                        2035,
                        65
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                55,
                [
                    ValueBuilder::init(
                        2036,
                        64
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                56,
                [
                    ValueBuilder::init(
                        2037,
                        63
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                57,
                [
                    ValueBuilder::init(
                        2038,
                        62
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                58,
                [
                    ValueBuilder::init(
                        2039,
                        61
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                59,
                [
                    ValueBuilder::init(
                        2040,
                        60
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                60,
                [
                    ValueBuilder::init(
                        2041,
                        59
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            AnnuityPriceBuilder::init(
                61,
                [
                    ValueBuilder::init(
                        2042,
                        58
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->currentAnnuityBalance(35000)
    ->currentAnnuityIncome(176.76)
    ->retirementIncomeGoal(25000)
    ->drawdownAgeSs(64)
    ->incomeFromSs(10000)
    ->otherIncome(25000)
    ->currentPortfolioId(null)
    ->calculateRetirementIncomeGoal(false)
    ->additionalProperty('balanceProportion', ApiHelper::deserialize('0.1'))
    ->additionalProperty('currAge', ApiHelper::deserialize('43'))
    ->additionalProperty('jobTenure', ApiHelper::deserialize('31'))
    ->additionalProperty('maritalStatus', ApiHelper::deserialize('"married"'))
    ->additionalProperty('spousalSalary', ApiHelper::deserialize('250000'))
    ->build();
```

