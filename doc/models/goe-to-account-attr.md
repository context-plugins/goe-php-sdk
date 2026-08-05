
# Goe to Account Attr

*This model accepts additional fields of type array.*

## Structure

`GoeToAccountAttr`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountId` | `string` | Required | Used to identify an account | getAccountId(): string | setAccountId(string accountId): void |
| `accountType` | `?string` | Optional | Defines the type of account given.                    In the case of TDA and Roth accounts, the possible ‘accountType’ are: “401k” and “IRA”.                     In the case of Taxable account, ‘accountType’ does not exist and this field can be passed as null.                     In future releases, the recommendations would be tuned to the ‘accountType’. | getAccountType(): ?string | setAccountType(?string accountType): void |
| `taxabilityType` | `string` | Required | Defines the nature of the account. <br>                        “T”: taxable account <br>                        “D”: tax deferred account <br>                        “F”: Roth account | getTaxabilityType(): string | setTaxabilityType(string taxabilityType): void |
| `memberIDs` | `string[]` | Required | List of member IDs that have claim over a single account.                         It is recommended to have an aggregated “taxable” account for all members in the household.                         In casethe case of tda / roth accounts, different members of a household can have different accounts.                         For MVP, exactly one member should be passed in the request payload. | getMemberIDs(): array | setMemberIDs(array memberIDs): void |
| `currentBalance` | `int` | Required | Account balance as of the current date | getCurrentBalance(): int | setCurrentBalance(int currentBalance): void |
| `currentHoldings` | [`GoeToCategory[]`](../../doc/models/goe-to-category.md) | Required | Details of the holdings in an account | getCurrentHoldings(): array | setCurrentHoldings(array currentHoldings): void |
| `cashflowDetails` | [`GoeToCashflowDetails2`](../../doc/models/goe-to-cashflow-details-2.md) | Required | Details of infusions i.e., money deposited in an account | getCashflowDetails(): GoeToCashflowDetails2 | setCashflowDetails(GoeToCashflowDetails2 cashflowDetails): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoeToAccountAttrBuilder;
use GoeapiLib\Models\Builders\GoeToCategoryBuilder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\GoeToCashflowDetails2Builder;

$goeToAccountAttr = GoeToAccountAttrBuilder::init(
    '5',
    'T',
    [
        'memberIDs4'
    ],
    14589,
    [
        GoeToCategoryBuilder::init(
            'CASH',
            '10',
            1,
            14589,
            14589
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    GoeToCashflowDetails2Builder::init(
        '01-03-2024',
        '01-11-2032'
    )
        ->cashflowAmt(
            [
                237.45
            ]
        )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->accountType('401k')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

