
# Sign In Input Model

*This model accepts additional fields of type array.*

## Structure

`SignInInputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `email` | `string` | Required | Email to login. | getEmail(): string | setEmail(string email): void |
| `password` | `string` | Required | Password to login. | getPassword(): string | setPassword(string password): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\SignInInputModelBuilder;
use GoeapiLib\ApiHelper;

$signInInputModel = SignInInputModelBuilder::init(
    'abc@abc.com',
    'Gpattm@#124'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

