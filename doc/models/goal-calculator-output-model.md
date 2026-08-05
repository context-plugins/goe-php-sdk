
# Goal Calculator Output Model

*This model accepts additional fields of type array.*

## Structure

`GoalCalculatorOutputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | Status code for the response. | getStatusCode(): int | setStatusCode(int statusCode): void |
| `message` | `string` | Required | Returns appropriate message for each status code. | getMessage(): string | setMessage(string message): void |
| `body` | [`GoalCalculatorResponseBodyModel`](../../doc/models/goal-calculator-response-body-model.md) | Required | - | getBody(): GoalCalculatorResponseBodyModel | setBody(GoalCalculatorResponseBodyModel body): void |
| `adviceId` | `string` | Required | Unique identifier for each response. The ID can be used as an input in the /api/goe-api/advice-status API request. | getAdviceId(): string | setAdviceId(string adviceId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoalCalculatorOutputModelBuilder;
use GoeapiLib\Models\Builders\GoalCalculatorResponseBodyModelBuilder;
use GoeapiLib\Models\Builders\CashFlowDictBuilder;
use GoeapiLib\ApiHelper;

$goalCalculatorOutputModel = GoalCalculatorOutputModelBuilder::init(
    200,
    'Success',
    GoalCalculatorResponseBodyModelBuilder::init(
        20.9,
        [
            0,
            4000,
            4000,
            -477921,
            -477921
        ]
    )
        ->cashflow(
            [
                null,
                CashFlowDictBuilder::init(
                    '',
                    0.0
                )->build(),
                CashFlowDictBuilder::init(
                    '',
                    0.0
                )->build()
            ]
        )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    'adviceID6'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

