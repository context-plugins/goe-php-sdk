
# Validation Message Two Exception

*This model accepts additional fields of type array.*

## Structure

`ValidationMessageTwoException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | statuscode | getStatusCode(): int | setStatusCode(int statusCode): void |
| `message` | `string` | Required | Validation Error | getMessage(): string | setMessage(string message): void |
| `body` | `string` | Required | Validation error message | getBody(): string | setBody(string body): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

