
# Ews Input Model

*This model accepts additional fields of type array.*

## Structure

`EwsInputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalProfile` | [`EwsGoalProfile`](../../doc/models/ews-goal-profile.md) | Required | - | getGoalProfile(): EwsGoalProfile | setGoalProfile(EwsGoalProfile goalProfile): void |
| `investmentDetails` | [`EwsInvestmentDetails2`](../../doc/models/ews-investment-details-2.md) | Required | Contains all common investment details and the investment list. | getInvestmentDetails(): EwsInvestmentDetails2 | setInvestmentDetails(EwsInvestmentDetails2 investmentDetails): void |
| `riskProfile` | [`string(Riskprofile)`](../../doc/models/riskprofile.md) | Required | The risk tolerance profile selected by the user. This is defined at the user level, not per goal. | getRiskProfile(): string | setRiskProfile(string riskProfile): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EwsInputModelBuilder;
use GoeapiLib\Models\Builders\EwsGoalProfileBuilder;
use GoeapiLib\Models\Builders\EwsGoalProfileItemBuilder;
use GoeapiLib\Models\Goalpriority;
use GoeapiLib\Models\Scenariotype;
use GoeapiLib\Models\Goalfrequency;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\EwsInvestmentDetails2Builder;
use GoeapiLib\Models\Builders\EwsInvestmentItemBuilder;
use GoeapiLib\Models\Builders\EwsAccountInfusionItemBuilder;
use GoeapiLib\Models\Infusiontype;
use GoeapiLib\Models\Riskprofile;

$ewsInputModel = EwsInputModelBuilder::init(
    EwsGoalProfileBuilder::init(
        [
            EwsGoalProfileItemBuilder::init(
                600000,
                '01-01-2028',
                '01-12-2030',
                'G_1',
                Goalpriority::NEED,
                Scenariotype::RETIREMENT,
                Goalfrequency::YEARLY
            )
                ->bequestAmount(0)
                ->goalName('Retirement Living Expenses')
                ->goalType('goalType6')
                ->goalRank(1)
                ->currentPortfolioId(228)
                ->portfolioSetLabel('default')
                ->accountMapping(
                    
                )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            EwsGoalProfileItemBuilder::init(
                550000,
                '01-12-2030',
                '01-12-2030',
                'G_2',
                Goalpriority::WANT,
                Scenariotype::REGULAR,
                Goalfrequency::YEARLY
            )
                ->bequestAmount(0)
                ->goalName('Child\'s College Fund')
                ->goalType('goalType6')
                ->goalRank(2)
                ->currentPortfolioId(228)
                ->portfolioSetLabel('default')
                ->accountMapping(
                    
                )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    EwsInvestmentDetails2Builder::init(
        45,
        [
            EwsInvestmentItemBuilder::init(
                'A_1',
                160000,
                [
                    EwsAccountInfusionItemBuilder::init(
                        '08-01-2026',
                        0
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    EwsAccountInfusionItemBuilder::init(
                        '01-01-2027',
                        180000
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    EwsAccountInfusionItemBuilder::init(
                        '01-01-2028',
                        180000
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    EwsAccountInfusionItemBuilder::init(
                        '01-01-2029',
                        180000
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build(),
                    EwsAccountInfusionItemBuilder::init(
                        '01-01-2030',
                        180000
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ],
                '01-01-2030',
                Infusiontype::YEARLY
            )
                ->fundingType('incomeSources')
                ->accountType('accountType0')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
        ->currDate('08-01-2026')
        ->retirementAge(134)
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    Riskprofile::AGGRESSIVE
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

