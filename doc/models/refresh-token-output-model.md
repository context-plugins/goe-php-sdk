
# Refresh Token Output Model

*This model accepts additional fields of type array.*

## Structure

`RefreshTokenOutputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `authenticationResult` | [`AuthenticationResult`](../../doc/models/authentication-result.md) | Required | - | getAuthenticationResult(): AuthenticationResult | setAuthenticationResult(AuthenticationResult authenticationResult): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\RefreshTokenOutputModelBuilder;
use GoeapiLib\Models\Builders\AuthenticationResultBuilder;
use GoeapiLib\ApiHelper;

$refreshTokenOutputModel = RefreshTokenOutputModelBuilder::init(
    AuthenticationResultBuilder::init(
        'AccessToken8',
        78,
        'IdToken0',
        'RefreshToken4',
        'Scope8',
        'TokenType0'
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

