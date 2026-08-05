
# Account

*This model accepts additional fields of type array.*

## Structure

`Account`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountId` | `string` | Required | Used to identify an account | getAccountId(): string | setAccountId(string accountId): void |
| `accountType` | `?string` | Optional | In the case of TDA and Roth accounts, the possible ‘accountType’ are: “401k” and “IRA”.                     In the case of Taxable account, ‘accountType’ does not exist and this field can be passed as null. | getAccountType(): ?string | setAccountType(?string accountType): void |
| `taxabilityType` | `string` | Required | Defines the nature of the account.<br>                        “T”: taxable account <br>                        “D”: tax deferred account <br>                        “F”: Roth account | getTaxabilityType(): string | setTaxabilityType(string taxabilityType): void |
| `memberIDs` | `string[]` | Required | List of member IDs that have claim over a single account.                     For MVP, exactly one member should be passed in the request payload. | getMemberIDs(): array | setMemberIDs(array memberIDs): void |
| `currentBalance` | `float` | Required | Account balance as of the current date | getCurrentBalance(): float | setCurrentBalance(float currentBalance): void |
| `currentHoldings` | [`Category[]`](../../doc/models/category.md) | Required | Details of the holdings in an account | getCurrentHoldings(): array | setCurrentHoldings(array currentHoldings): void |
| `cashflowDetails` | [`CashflowDetails2`](../../doc/models/cashflow-details-2.md) | Required | Details of infusions i.e., money deposited in an account | getCashflowDetails(): CashflowDetails2 | setCashflowDetails(CashflowDetails2 cashflowDetails): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\AccountBuilder;
use GoeapiLib\Models\Builders\CategoryBuilder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\CashflowDetails2Builder;

$account = AccountBuilder::init(
    '5',
    'T',
    [
        'memberIDs0',
        'memberIDs1',
        'memberIDs2'
    ],
    14589,
    [
        CategoryBuilder::init(
            'CASH',
            '10',
            1,
            200000,
            14589
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    CashflowDetails2Builder::init(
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
        ->build()
)
    ->accountType('401k')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

