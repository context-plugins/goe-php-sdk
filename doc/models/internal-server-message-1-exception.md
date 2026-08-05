
# Internal Server Message 1 Exception

*This model accepts additional fields of type array.*

## Structure

`InternalServerMessage1Exception`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `message` | `string` | Required | error message | getMessage(): string | setMessage(string message): void |
| `statusCode` | `int` | Required | statuscode | getStatusCode(): int | setStatusCode(int statusCode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

