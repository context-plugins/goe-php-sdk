
# Forgot Password Output Model

*This model accepts additional fields of type array.*

## Structure

`ForgotPasswordOutputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `success` | `bool` | Required | Returns either ‘true’ or ‘false’ | getSuccess(): bool | setSuccess(bool success): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\ForgotPasswordOutputModelBuilder;
use GoeapiLib\ApiHelper;

$forgotPasswordOutputModel = ForgotPasswordOutputModelBuilder::init(
    false
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

