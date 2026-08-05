
# Change Password Output Model

*This model accepts additional fields of type array.*

## Structure

`ChangePasswordOutputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `success` | `bool` | Required | Returns ‘true’ when successful and ‘false’ when failed. | getSuccess(): bool | setSuccess(bool success): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\ChangePasswordOutputModelBuilder;
use GoeapiLib\ApiHelper;

$changePasswordOutputModel = ChangePasswordOutputModelBuilder::init(
    false
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

