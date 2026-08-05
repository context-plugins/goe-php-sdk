
# Bulk Upsert Advice

*This model accepts additional fields of type array.*

## Structure

`BulkUpsertAdvice`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `status` | `string` | Required | Provides the status of the response. | getStatus(): string | setStatus(string status): void |
| `updated` | `string[]` | Required | Provides a list of Advice IDs that were successfully passed. | getUpdated(): array | setUpdated(array updated): void |
| `failed` | `string[]` | Required | Provides a list of Advice IDs that were not passed. | getFailed(): array | setFailed(array failed): void |
| `invalidIds` | `string[]` | Required | Provides a list of Advice IDs that are invalid, and not passed. | getInvalidIds(): array | setInvalidIds(array invalidIds): void |
| `totalProcessed` | `int` | Required | Provides a count of how many Advice IDs were passed. | getTotalProcessed(): int | setTotalProcessed(int totalProcessed): void |
| `chunksProcessed` | `?int` | Optional | Provides a count of how many Advice ID chunks were passed.<br><br>**Default**: `0` | getChunksProcessed(): ?int | setChunksProcessed(?int chunksProcessed): void |
| `message` | `string` | Required | Provides the response message. | getMessage(): string | setMessage(string message): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\BulkUpsertAdviceBuilder;
use GoeapiLib\ApiHelper;

$bulkUpsertAdvice = BulkUpsertAdviceBuilder::init(
    'status6',
    [
        'updated5',
        'updated6'
    ],
    [
        'failed4'
    ],
    [
        'invalid_ids4'
    ],
    138,
    'message2'
)
    ->chunksProcessed(0)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

