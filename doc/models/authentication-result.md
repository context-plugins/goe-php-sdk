
# Authentication Result

*This model accepts additional fields of type array.*

## Structure

`AuthenticationResult`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accessToken` | `string` | Required | - | getAccessToken(): string | setAccessToken(string accessToken): void |
| `expiresIn` | `int` | Required | - | getExpiresIn(): int | setExpiresIn(int expiresIn): void |
| `idToken` | `string` | Required | - | getIdToken(): string | setIdToken(string idToken): void |
| `refreshToken` | `string` | Required | - | getRefreshToken(): string | setRefreshToken(string refreshToken): void |
| `scope` | `string` | Required | - | getScope(): string | setScope(string scope): void |
| `tokenType` | `string` | Required | - | getTokenType(): string | setTokenType(string tokenType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\AuthenticationResultBuilder;
use GoeapiLib\ApiHelper;

$authenticationResult = AuthenticationResultBuilder::init(
    'AccessToken4',
    72,
    'IdToken6',
    'RefreshToken0',
    'Scope4',
    'TokenType4'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

