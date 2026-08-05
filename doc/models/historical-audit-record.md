
# Historical Audit Record

*This model accepts additional fields of type array.*

## Structure

`HistoricalAuditRecord`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `adviceId` | `string` | Required | Unique identifier for each response. The ID can be used as an input in the /api/goe-api/advice-status API request. | getAdviceId(): string | setAdviceId(string adviceId): void |
| `createdAt` | `string` | Required | The timestamp indicating when the advice record was created. | getCreatedAt(): string | setCreatedAt(string createdAt): void |
| `userEmail` | `?string` | Optional | The email address associated with the Platform Partner who made the initial API request. | getUserEmail(): ?string | setUserEmail(?string userEmail): void |
| `apiName` | `?string` | Optional | The name of the API endpoint that was invoked for the initial API request. | getApiName(): ?string | setApiName(?string apiName): void |
| `payload` | `array` | Required | The full request payload provided when the historical API request was made. | getPayload(): array | setPayload(array payload): void |
| `response` | `array` | Required | The response returned by the API for the historical API request. | getResponse(): array | setResponse(array response): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\HistoricalAuditRecordBuilder;
use GoeapiLib\ApiHelper;

$historicalAuditRecord = HistoricalAuditRecordBuilder::init(
    'adviceId0',
    'createdAt6',
    ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'),
    ApiHelper::deserialize('{"key1":"val1","key2":"val2"}')
)
    ->userEmail('userEmail8')
    ->apiName('apiName2')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

