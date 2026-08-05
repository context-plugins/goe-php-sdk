# Auth

```php
$authApi = $client->getAuthApi();
```

## Class Name

`AuthApi`

## Methods

* [Sign In](../../doc/controllers/auth.md#sign-in)
* [Forgot Password](../../doc/controllers/auth.md#forgot-password)
* [Change Password](../../doc/controllers/auth.md#change-password)
* [Refresh Token](../../doc/controllers/auth.md#refresh-token)


# Sign In

Okta signin

:information_source: **Note** This endpoint does not require authentication.

```php
function signIn(SignInInputModel $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SignInInputModel`](../../doc/models/sign-in-input-model.md) | Body, Required | - |

## Response Type

**200**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`SignInOutputModel`](../../doc/models/sign-in-output-model.md).

## Example Usage

```php
$body = SignInInputModelBuilder::init(
    'abc@abc.com',
    'Gpattm@#124'
)->build();

$authApi = $client->getAuthApi();
$apiResponse = $authApi->signIn($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'SignInOutputModel:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "AuthenticationResult": {
    "AccessToken": "",
    "ExpiresIn": 3600,
    "IdToken": "",
    "RefreshToken": "",
    "Scope": "offline_access openid",
    "TokenType": "Bearer"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidationMessageTwoException`](../../doc/models/validation-message-two-exception.md) |
| 500 | Internal Server Error | [`InternalServerMessage1Exception`](../../doc/models/internal-server-message-1-exception.md) |


# Forgot Password

Okta forgot password

:information_source: **Note** This endpoint does not require authentication.

```php
function forgotPassword(ForgotPasswordInputModel $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ForgotPasswordInputModel`](../../doc/models/forgot-password-input-model.md) | Body, Required | - |

## Response Type

**200**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`ForgotPasswordOutputModel`](../../doc/models/forgot-password-output-model.md).

## Example Usage

```php
$body = ForgotPasswordInputModelBuilder::init(
    'abc@abc.com'
)->build();

$authApi = $client->getAuthApi();
$apiResponse = $authApi->forgotPassword($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'ForgotPasswordOutputModel:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "success": true
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidationMessageTwoException`](../../doc/models/validation-message-two-exception.md) |
| 500 | Internal Server Error | [`InternalServerMessage1Exception`](../../doc/models/internal-server-message-1-exception.md) |


# Change Password

Okta forgot password

:information_source: **Note** This endpoint does not require authentication.

```php
function changePassword(ChangePasswordInputModel $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`ChangePasswordInputModel`](../../doc/models/change-password-input-model.md) | Body, Required | - |

## Response Type

**200**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`ChangePasswordOutputModel`](../../doc/models/change-password-output-model.md).

## Example Usage

```php
$body = ChangePasswordInputModelBuilder::init(
    'abc@abc.com',
    'oldpass@#&7',
    'newpass@#&7'
)->build();

$authApi = $client->getAuthApi();
$apiResponse = $authApi->changePassword($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'ChangePasswordOutputModel:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "success": true
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ValidationMessageTwoException`](../../doc/models/validation-message-two-exception.md) |
| 500 | Internal Server Error | [`InternalServerMessage1Exception`](../../doc/models/internal-server-message-1-exception.md) |


# Refresh Token

Okta refresh token

:information_source: **Note** This endpoint does not require authentication.

```php
function refreshToken(RefreshTokenInputModel $body): ApiResponse
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`RefreshTokenInputModel`](../../doc/models/refresh-token-input-model.md) | Body, Required | - |

## Response Type

**200**: Successful response

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` method on this instance returns the response data which is of type [`RefreshTokenOutputModel`](../../doc/models/refresh-token-output-model.md).

## Example Usage

```php
$body = RefreshTokenInputModelBuilder::init(
    'HEpb6yNYH68XTFING3a_RkqLHOgFosQv5-7W0_So3VE'
)->build();

$authApi = $client->getAuthApi();
$apiResponse = $authApi->refreshToken($body);

// Extracting response status code
var_dump($apiResponse->getStatusCode());
// Extracting response headers
var_dump($apiResponse->getHeaders());

if ($apiResponse->isSuccess()) {
    echo 'RefreshTokenOutputModel:';
    var_dump($apiResponse->getResult());
} else {
    $error = $apiResponse->getResult();
    var_dump($error);
}
```

## Example Response *(as JSON)*

```json
{
  "AuthenticationResult": {
    "TokenType": "Bearer",
    "ExpiresIn": 3600,
    "AccessToken": "",
    "Scope": "offline_access openid",
    "RefreshToken": "",
    "IdToken": ""
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`RefreshTokenStatusException`](../../doc/models/refresh-token-status-exception.md) |
| 500 | Internal Server Error | [`InternalServerMessage1Exception`](../../doc/models/internal-server-message-1-exception.md) |

