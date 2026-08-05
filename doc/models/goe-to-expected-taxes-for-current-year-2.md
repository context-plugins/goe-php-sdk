
# Goe to Expected Taxes for Current Year 2

Details of the taxes as received from LifeYield. <br>                    Note: <br>                    The taxes pertain to accounts that are under GOE’s discretion & are computed, in this dictionary, only for current financial year.

*This model accepts additional fields of type array.*

## Structure

`GoeToExpectedTaxesForCurrentYear2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `federalOrdinaryIncomeTaxLiability` | `float` | Required | Income tax for current financial year due to following:  <br>                    •	Withdrawals from TDA (if any)  <br>                    •	Social Security (if any)  <br>                    •	RMD  <br>                    •	Unqualified dividend (if any)  <br>                    •	Interest Income (if any) | getFederalOrdinaryIncomeTaxLiability(): float | setFederalOrdinaryIncomeTaxLiability(float federalOrdinaryIncomeTaxLiability): void |
| `federalQualifiedDividendsTaxLiability` | `float` | Required | Long Term Capital Gains Taxes on dividends received during the current financial year. | getFederalQualifiedDividendsTaxLiability(): float | setFederalQualifiedDividendsTaxLiability(float federalQualifiedDividendsTaxLiability): void |
| `federalCapitalGainsRebalancingLiability` | `float` | Required | Capital gains due to rebalancing of the taxable accounts during the financial year. | getFederalCapitalGainsRebalancingLiability(): float | setFederalCapitalGainsRebalancingLiability(float federalCapitalGainsRebalancingLiability): void |
| `federalCapitalGainsWithdrawalLiability` | `float` | Required | Capital gains due to withdrawal from the taxable accounts during the financial year. | getFederalCapitalGainsWithdrawalLiability(): float | setFederalCapitalGainsWithdrawalLiability(float federalCapitalGainsWithdrawalLiability): void |
| `federalEarlyDistributionPenalty` | `float` | Required | A 10% penalty is levied when tax deferred account is used to meet withdrawals during the current financial year. | getFederalEarlyDistributionPenalty(): float | setFederalEarlyDistributionPenalty(float federalEarlyDistributionPenalty): void |
| `federalTaxDueToRmd` | `float` | Required | Taxes due to RMD due in the current financial year. | getFederalTaxDueToRmd(): float | setFederalTaxDueToRmd(float federalTaxDueToRmd): void |
| `federalTaxDueToSocialSecurity` | `float` | Required | Ordinary income tax due to social security received in the current financial year.             For MVP, only 85% of social security is taxed at the effective rate | getFederalTaxDueToSocialSecurity(): float | setFederalTaxDueToSocialSecurity(float federalTaxDueToSocialSecurity): void |
| `federalTotalTaxLiability` | `float` | Required | Total expected taxes due in the current year | getFederalTotalTaxLiability(): float | setFederalTotalTaxLiability(float federalTotalTaxLiability): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoeToExpectedTaxesForCurrentYear2Builder;
use GoeapiLib\ApiHelper;

$goeToExpectedTaxesForCurrentYear2 = GoeToExpectedTaxesForCurrentYear2Builder::init(
    0,
    0,
    0,
    0,
    0.15,
    0.15,
    0.15,
    0.15
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

