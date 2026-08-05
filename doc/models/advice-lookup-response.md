
# Advice Lookup Response

*This model accepts additional fields of type array.*

## Structure

`AdviceLookupResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | Status code for the response. | getStatusCode(): int | setStatusCode(int statusCode): void |
| `message` | `string` | Required | Returns appropriate message for each status code. | getMessage(): string | setMessage(string message): void |
| `body` | [`HistoricalAuditRecord`](../../doc/models/historical-audit-record.md) | Required | - | getBody(): HistoricalAuditRecord | setBody(HistoricalAuditRecord body): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\AdviceLookupResponseBuilder;
use GoeapiLib\Models\Builders\HistoricalAuditRecordBuilder;
use GoeapiLib\ApiHelper;

$adviceLookupResponse = AdviceLookupResponseBuilder::init(
    60,
    'message4',
    HistoricalAuditRecordBuilder::init(
        'adviceId6',
        'createdAt0',
        ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'),
        ApiHelper::deserialize('{"key1":"val1","key2":"val2"}')
    )
        ->userEmail('userEmail4')
        ->apiName('apiName6')
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

