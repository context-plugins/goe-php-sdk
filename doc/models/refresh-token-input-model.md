
# Refresh Token Input Model

*This model accepts additional fields of type array.*

## Structure

`RefreshTokenInputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `refreshToken` | `string` | Required | Refresh Token. | getRefreshToken(): string | setRefreshToken(string refreshToken): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\RefreshTokenInputModelBuilder;
use GoeapiLib\ApiHelper;

$refreshTokenInputModel = RefreshTokenInputModelBuilder::init(
    'HEpb6yNYH68XTFING3a_RkqLHOgFosQv5-7W0_So3VE'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

