
# Ews Investment Details 2

Contains all common investment details and the investment list.

*This model accepts additional fields of type array.*

## Structure

`EwsInvestmentDetails2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `currDate` | `?string` | Optional | The current date, same as in RunPipe API. If not given then it takes the current system date. | getCurrDate(): ?string | setCurrDate(?string currDate): void |
| `currentAge` | `int` | Required | The current age of the investor.<br><br>**Constraints**: `>= 0` | getCurrentAge(): int | setCurrentAge(int currentAge): void |
| `retirementAge` | `?int` | Optional | The retirement age of the investor. | getRetirementAge(): ?int | setRetirementAge(?int retirementAge): void |
| `investmentList` | [`EwsInvestmentItem[]`](../../doc/models/ews-investment-item.md) | Required | The list of investment accounts with their details. | getInvestmentList(): array | setInvestmentList(array investmentList): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EwsInvestmentDetails2Builder;
use GoeapiLib\Models\Builders\EwsInvestmentItemBuilder;
use GoeapiLib\Models\Builders\EwsAccountInfusionItemBuilder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Infusiontype;

$ewsInvestmentDetails2 = EwsInvestmentDetails2Builder::init(
    80,
    [
        EwsInvestmentItemBuilder::init(
            'investmentId2',
            66,
            [
                EwsAccountInfusionItemBuilder::init(
                    'date0',
                    99.86
                )
                    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                    ->build()
            ],
            'endDate2',
            Infusiontype::MONTHLY
        )
            ->fundingType('fundingType4')
            ->accountType('accountType0')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->currDate('currDate2')
    ->retirementAge(206)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

