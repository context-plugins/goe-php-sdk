
# Tax Rates Dic 2

Consists of tax rates applicable pre & post-retirement for the entire household

*This model accepts additional fields of type array.*

## Structure

`TaxRatesDic2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `ltcgPreRetirement` | `float` | Required | Pre-retirement Long Term Capital Gains tax on profits & qualified dividends due to capital appreciation.                         LTCG is applicable only on taxable accounts.<br><br>**Constraints**: `>= 0`, `<= 1` | getLtcgPreRetirement(): float | setLtcgPreRetirement(float ltcgPreRetirement): void |
| `ltcgPostRetirement` | `float` | Required | Post-retirement Long Term Capital Gains tax on profits & qualified dividends due to capital appreciation.                         LTCG is applicable only on taxable accounts.<br><br>**Constraints**: `>= 0`, `<= 1` | getLtcgPostRetirement(): float | setLtcgPostRetirement(float ltcgPostRetirement): void |
| `etrPreRetirement` | `float` | Required | Pre-retirement Effective tax rate applicable on profits due to: <br>                    Unqualified Dividend <br>                    Interest Income <br>                    Social Security Income <br>                    TDA Withdrawal<br><br>**Constraints**: `>= 0`, `<= 1` | getEtrPreRetirement(): float | setEtrPreRetirement(float etrPreRetirement): void |
| `etrPostRetirement` | `float` | Required | Post-retirement Effective tax rate applicable on profits due to: <br>                    Unqualified Dividend <br>                    Interest Income <br>                    Social Security Income <br>                    TDA Withdrawal (including RMD)<br><br>**Constraints**: `>= 0`, `<= 1` | getEtrPostRetirement(): float | setEtrPostRetirement(float etrPostRetirement): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\TaxRatesDic2Builder;
use GoeapiLib\ApiHelper;

$taxRatesDic2 = TaxRatesDic2Builder::init(
    0.15,
    0.15,
    0.15,
    0.15
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

