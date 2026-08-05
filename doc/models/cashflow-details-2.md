
# Cashflow Details 2

Details of infusions i.e., money deposited in an account

*This model accepts additional fields of type array.*

## Structure

`CashflowDetails2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `startDate` | `string` | Required | The date associated with the first infusion in the account.                     Valid Date Format: 'DD-MM-YYYY' | getStartDate(): string | setStartDate(string startDate): void |
| `endDate` | `string` | Required | The date corresponding to the last infusion in the account. | getEndDate(): string | setEndDate(string endDate): void |
| `cashflowAmt` | `?(float[])` | Optional | List of infusions associated with an account.             The first element of the list denotes the infusion as on “startDate”. The last element corresponds to infusion on the “endDate”.             The start date should be greater current date. If there is an infusion on the current date, it is accounted for in the currentBalance field.             Important: <br>            All infusions b/w “startDate” and “endDate” are assumed to occur, yearly, on the “cashflowDate”. | getCashflowAmt(): ?array | setCashflowAmt(?array cashflowAmt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\CashflowDetails2Builder;
use GoeapiLib\ApiHelper;

$cashflowDetails2 = CashflowDetails2Builder::init(
    '01-03-2024',
    '01-11-2032'
)
    ->cashflowAmt(
        [
            2500,
            2575
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

