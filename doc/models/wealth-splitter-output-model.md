
# Wealth Splitter Output Model

*This model accepts additional fields of type array.*

## Structure

`WealthSplitterOutputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | Status code for the response. | getStatusCode(): int | setStatusCode(int statusCode): void |
| `message` | `string` | Required | Returns appropriate message for each status code. | getMessage(): string | setMessage(string message): void |
| `body` | `array` | Required | - | getBody(): array | setBody(array body): void |
| `goalResponseList` | [`GoalResponseItem[]`](../../doc/models/goal-response-item.md) | Required | Optimal wealth split details for all goals | getGoalResponseList(): array | setGoalResponseList(array goalResponseList): void |
| `requestType` | `string` | Required | - | getRequestType(): string | setRequestType(string requestType): void |
| `adviceId` | `string` | Required | Unique identifier for each response. The ID can be used as an input in the /api/goe-api/advice-status API request. | getAdviceId(): string | setAdviceId(string adviceId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\WealthSplitterOutputModelBuilder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\GoalResponseItemBuilder;

$wealthSplitterOutputModel = WealthSplitterOutputModelBuilder::init(
    200,
    'Success',
    ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'),
    [
        GoalResponseItemBuilder::init(
            'Goal1',
            'Saving',
            141412,
            1114000,
            1038906,
            -75094,
            'Underfunded'
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    ],
    'requestType8',
    'adviceID6'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

