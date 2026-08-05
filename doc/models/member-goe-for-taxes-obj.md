
# Member Goe for Taxes Obj

*This model accepts additional fields of type array.*

## Structure

`MemberGoeForTaxesObj`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `memberType` | [`string(MemberType)`](../../doc/models/member-type.md) | Required | Indicates the importance of member of to a household.             Usually, a higher earning member is assigned as “Primary” member. | getMemberType(): string | setMemberType(string memberType): void |
| `memberId` | `string` | Required | Identifier unique to each member of the household | getMemberId(): string | setMemberId(string memberId): void |
| `dob` | `string` | Required | Date of birth of a member in the household.                     Used for checking early withdrawal possibility from                     the retirement accounts & the Social Security calculations.                     Valid input format is date: MM-YYYY | getDob(): string | setDob(string dob): void |
| `currentAge` | `int` | Required | Current age of the household member | getCurrentAge(): int | setCurrentAge(int currentAge): void |
| `retirementAge` | `int` | Required | Retirement age of the household member | getRetirementAge(): int | setRetirementAge(int retirementAge): void |
| `currentSalary` | `float` | Required | Current salary of the household member.                        Used for Social Security calculations | getCurrentSalary(): float | setCurrentSalary(float currentSalary): void |
| `socialSecurityStartAge` | `int` | Required | Custom age at which the member wishes to receive her Social Security benefits | getSocialSecurityStartAge(): int | setSocialSecurityStartAge(int socialSecurityStartAge): void |
| `tdaBalanceForRmd` | `?float` | Optional | The previous year’s ending TDA account balance that canbe used to compute the first year’s RMD value.                     Can be ignored and removed from the payload no info is available. GOE will consider the current TDA account balance as a proxy | getTdaBalanceForRmd(): ?float | setTdaBalanceForRmd(?float tdaBalanceForRmd): void |
| `rmdUtilized` | `?float` | Optional | In the event the RMD computations are desired for the current financial year,                     this field specifies the amount of RMD already taken out before the GOE call was made.                     Can be ignored removed from the payload if not applicable | getRmdUtilized(): ?float | setRmdUtilized(?float rmdUtilized): void |
| `existingMonthlySocialSecurityAmount` | `?float` | Optional | In the event when the user is already receiving the SS amount and             their ‘currentAge’ is greater than the ‘socialSecurityStartAge’,             they should not use the Social Security income calculator and can simply mention that monthly amount in this parameter. | getExistingMonthlySocialSecurityAmount(): ?float | setExistingMonthlySocialSecurityAmount(?float existingMonthlySocialSecurityAmount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\MemberGoeForTaxesObjBuilder;
use GoeapiLib\Models\MemberType;
use GoeapiLib\ApiHelper;

$memberGoeForTaxesObj = MemberGoeForTaxesObjBuilder::init(
    MemberType::PRIMARY,
    'memberID0',
    'DOB0',
    55,
    130,
    194.82,
    62
)
    ->tdaBalanceForRmd(66.8)
    ->rmdUtilized(2000)
    ->existingMonthlySocialSecurityAmount(1000)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

