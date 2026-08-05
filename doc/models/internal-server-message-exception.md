
# Internal Server Message Exception

*This model accepts additional fields of type array.*

## Structure

`InternalServerMessageException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `message` | `string` | Required | message | getMessage(): string | setMessage(string message): void |
| `statusCode` | `int` | Required | statuscode | getStatusCode(): int | setStatusCode(int statusCode): void |
| `body` | `string` | Required | body | getBody(): string | setBody(string body): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

