
# Ews Investment Item

*This model accepts additional fields of type array.*

## Structure

`EwsInvestmentItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `investmentId` | `string` | Required | Unique identifier for the investment account. | getInvestmentId(): string | setInvestmentId(string investmentId): void |
| `fundingType` | `?string` | Optional | Funding type label for the account. | getFundingType(): ?string | setFundingType(?string fundingType): void |
| `accountType` | `?string` | Optional | Type of accounts used to map accounts to the goals. | getAccountType(): ?string | setAccountType(?string accountType): void |
| `lumpsumAmount` | `int` | Required | The initial investment amount available as of the current date.<br><br>**Constraints**: `>= 0` | getLumpsumAmount(): int | setLumpsumAmount(int lumpsumAmount): void |
| `accountInfusion` | [`EwsAccountInfusionItem[]`](../../doc/models/ews-account-infusion-item.md) | Required | Contains scheduled future contributions with their dates and amounts | getAccountInfusion(): array | setAccountInfusion(array accountInfusion): void |
| `endDate` | `string` | Required | The end date of the investment account. | getEndDate(): string | setEndDate(string endDate): void |
| `infusionType` | [`string(Infusiontype)`](../../doc/models/infusiontype.md) | Required | Specifies the frequency at which account contributions occur. | getInfusionType(): string | setInfusionType(string infusionType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EwsInvestmentItemBuilder;
use GoeapiLib\Models\Builders\EwsAccountInfusionItemBuilder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Infusiontype;

$ewsInvestmentItem = EwsInvestmentItemBuilder::init(
    'investmentId2',
    58,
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
    ->build();
```

