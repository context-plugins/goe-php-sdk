
# Member

*This model accepts additional fields of type array.*

## Structure

`Member`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `memberType` | [`string(MemberType1)`](../../doc/models/member-type-1.md) | Required | Usually, a higher earning member is assigned as “Primary” member.                     Does not impact any computation. | getMemberType(): string | setMemberType(string memberType): void |
| `memberId` | `string` | Required | Identifier unique to each member of the household             Does not impact any computation. | getMemberId(): string | setMemberId(string memberId): void |
| `dob` | `string` | Required | Date of birth of a member in the household.                     Important for Social Security, RMD, and early withdrawal penalties.                     Valid Date Format: 'MM-YYYY'. | getDob(): string | setDob(string dob): void |
| `currentAge` | `int` | Required | Current age of the household member | getCurrentAge(): int | setCurrentAge(int currentAge): void |
| `retirementAge` | `int` | Required | Retirement age of the household member | getRetirementAge(): int | setRetirementAge(int retirementAge): void |
| `currentSalary` | `float` | Required | Current salary of the household member.                         Used for Social Security calculations | getCurrentSalary(): float | setCurrentSalary(float currentSalary): void |
| `socialSecurityStartAge` | `int` | Required | Custom age at which the member wishes to receive her Social Security benefits | getSocialSecurityStartAge(): int | setSocialSecurityStartAge(int socialSecurityStartAge): void |
| `tdaBalanceForRmd` | `?float` | Optional | Optional field.                    If the RMD needs to be computed in the current financial year | getTdaBalanceForRmd(): ?float | setTdaBalanceForRmd(?float tdaBalanceForRmd): void |
| `rmdUtilized` | `?float` | Optional | Optional field.             In the event the RMD computations are desired for the current financial year,                 this field specifies the amount of RMD already taken out before the GOE call was made. | getRmdUtilized(): ?float | setRmdUtilized(?float rmdUtilized): void |
| `existingMonthlySocialSecurityAmount` | `?float` | Optional | In the event when the user is already receiving the SS amount and             their ‘currentAge’ is greater than the ‘socialSecurityStartAge’, , this field needs to have existing Social Security.             Otherwise, the field can be set as null. | getExistingMonthlySocialSecurityAmount(): ?float | setExistingMonthlySocialSecurityAmount(?float existingMonthlySocialSecurityAmount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\MemberBuilder;
use GoeapiLib\Models\MemberType1;
use GoeapiLib\ApiHelper;

$member = MemberBuilder::init(
    MemberType1::PRIMARY,
    '1234',
    '01-1973',
    55,
    65,
    100000,
    62
)
    ->tdaBalanceForRmd(79.5)
    ->rmdUtilized(115.94)
    ->existingMonthlySocialSecurityAmount(208.82)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

