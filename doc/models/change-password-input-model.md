
# Change Password Input Model

*This model accepts additional fields of type array.*

## Structure

`ChangePasswordInputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `email` | `string` | Required | Email of the user for change password. | getEmail(): string | setEmail(string email): void |
| `oldPassword` | `string` | Required | oldPassword for password change. | getOldPassword(): string | setOldPassword(string oldPassword): void |
| `newPassword` | `string` | Required | newPassword which will be used from now. | getNewPassword(): string | setNewPassword(string newPassword): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\ChangePasswordInputModelBuilder;
use GoeapiLib\ApiHelper;

$changePasswordInputModel = ChangePasswordInputModelBuilder::init(
    'abc@abc.com',
    'oldpass@#&7',
    'newpass@#&7'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

