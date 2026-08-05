
# Household Goe for Taxes Obj 2

contains all information about all the participants.

*This model accepts additional fields of type array.*

## Structure

`HouseholdGoeForTaxesObj2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `householdId` | `string` | Required | a unique id assigned to the entire household. | getHouseholdId(): string | setHouseholdId(string householdId): void |
| `stateOfResidence` | `?string` | Optional | State of residence in United States.                    This is an optional field. | getStateOfResidence(): ?string | setStateOfResidence(?string stateOfResidence): void |
| `memberList` | [`MemberGoeForTaxesObj[]`](../../doc/models/member-goe-for-taxes-obj.md) | Required | Contains details about members in the household. | getMemberList(): array | setMemberList(array memberList): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\HouseholdGoeForTaxesObj2Builder;
use GoeapiLib\Models\Builders\MemberGoeForTaxesObjBuilder;
use GoeapiLib\Models\MemberType;
use GoeapiLib\ApiHelper;

$householdGoeForTaxesObj2 = HouseholdGoeForTaxesObj2Builder::init(
    'house_1',
    [
        MemberGoeForTaxesObjBuilder::init(
            MemberType::PRIMARY,
            '1234',
            '12-1968',
            55,
            65,
            50000,
            62
        )
            ->tdaBalanceForRmd(10000)
            ->rmdUtilized(2000)
            ->existingMonthlySocialSecurityAmount(1000)
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ]
)
    ->stateOfResidence('CA')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

