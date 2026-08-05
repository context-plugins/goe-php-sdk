
# Forgot Password Input Model

*This model accepts additional fields of type array.*

## Structure

`ForgotPasswordInputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `email` | `string` | Required | Registered email to recieve password. | getEmail(): string | setEmail(string email): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\ForgotPasswordInputModelBuilder;
use GoeapiLib\ApiHelper;

$forgotPasswordInputModel = ForgotPasswordInputModelBuilder::init(
    'abc@abc.com'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

