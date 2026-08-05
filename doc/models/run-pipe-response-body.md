
# Run Pipe Response Body

*This model accepts additional fields of type array.*

## Structure

`RunPipeResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `analysisReport` | [`RunPipeAnalysisReport1`](../../doc/models/run-pipe-analysis-report-1.md) | Required | Captures various important recommendations and outputs from the GOE engine. | getAnalysisReport(): RunPipeAnalysisReport1 | setAnalysisReport(RunPipeAnalysisReport1 analysisReport): void |
| `pathReport` | [`PathReport1`](../../doc/models/path-report-1.md) | Required | Captures lookforward portfolio and wealth paths as calcualted by the GOE engine. | getPathReport(): PathReport1 | setPathReport(PathReport1 pathReport): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\RunPipeResponseBodyBuilder;
use GoeapiLib\Models\Builders\RunPipeAnalysisReport1Builder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\PathReport1Builder;
use GoeapiLib\Models\Builders\WealthPath2Builder;

$runPipeResponseBody = RunPipeResponseBodyBuilder::init(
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
    ->build();
```

