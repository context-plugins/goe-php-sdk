
# Refresh Token Status Exception

*This model accepts additional fields of type array.*

## Structure

`RefreshTokenStatusException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `body` | `?string` | Required | - | getBody(): ?string | setBody(?string body): void |
| `message` | `string` | Required | message | getMessage(): string | setMessage(string message): void |
| `statusCode` | `int` | Required | status code | getStatusCode(): int | setStatusCode(int statusCode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

