
# Internal Server Message General Exception

*This model accepts additional fields of type array.*

## Structure

`InternalServerMessageGeneralException`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `message` | `string` | Required | message | getMessage(): string | setMessage(string message): void |
| `statusCode` | `int` | Required | statuscode | getStatusCode(): int | setStatusCode(int statusCode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

