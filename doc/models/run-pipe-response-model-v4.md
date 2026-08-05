
# Run Pipe Response Model V4

*This model accepts additional fields of type array.*

## Structure

`RunPipeResponseModelV4`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | - | getStatusCode(): int | setStatusCode(int statusCode): void |
| `message` | `string` | Required | - | getMessage(): string | setMessage(string message): void |
| `body` | [`RunPipeResponseBody`](../../doc/models/run-pipe-response-body.md) | Required | - | getBody(): RunPipeResponseBody | setBody(RunPipeResponseBody body): void |
| `adviceId` | `string` | Required | Unique identifier for each response. The ID can be used as an input in the /api/goe-api/advice-status API request. | getAdviceId(): string | setAdviceId(string adviceId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\RunPipeResponseModelV4Builder;
use GoeapiLib\Models\Builders\RunPipeResponseBodyBuilder;
use GoeapiLib\Models\Builders\RunPipeAnalysisReport1Builder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\PathReport1Builder;
use GoeapiLib\Models\Builders\WealthPath2Builder;

$runPipeResponseModelV4 = RunPipeResponseModelV4Builder::init(
    52,
    'message4',
    RunPipeResponseBodyBuilder::init(
        RunPipeAnalysisReport1Builder::init(
            36
        )
            ->currentGoalProbability(0.99)
            ->meetGoalPriority(false)
            ->isGoalRealistic(false)
            ->oneTimeTopUp(126.44)
            ->yearlyTopUpAccumulation(100.16)
            ->monthlyTopUpAccumulation(198.96)
            ->yearlyTopUpDecumulation(117.08)
            ->monthlyTopUpDecumulation(32.26)
            ->recommendedTenure('recommendedTenure6')
            ->bankruptcyMsg('bankruptcyMsg4')
            ->message('message2')
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        PathReport1Builder::init(
            [
                219,
                220
            ],
            WealthPath2Builder::init()
                ->default(
                    [
                        94.4
                    ]
                )
                ->pessimistic(
                    [
                        35.74,
                        35.75,
                        35.76
                    ]
                )
                ->optimistic(
                    [
                        210.96,
                        210.97
                    ]
                )
                ->defaultPercentile('defaultPercentile6')
                ->pessimisticPercentile('pessimisticPercentile4')
                ->optimisticPercentile('optimisticPercentile6')
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build()
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    'adviceID2'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

