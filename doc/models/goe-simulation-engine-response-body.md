
# Goe Simulation Engine Response Body

*This model accepts additional fields of type array.*

## Structure

`GoeSimulationEngineResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `analysisReport` | [`AnalysisReport1`](../../doc/models/analysis-report-1.md) | Required | This section gives details of the GOE run for the original plan. | getAnalysisReport(): AnalysisReport1 | setAnalysisReport(AnalysisReport1 analysisReport): void |
| `analysisReportMod` | `string` | Required | In the event the original plan doesn’t meetnthe desired probability (in line with the priority),                     the plan is modified by dropping less important goal – denoted by lower priority.                     This is not applicable for the 1.0 version of GOE-SOFT. | getAnalysisReportMod(): string | setAnalysisReportMod(string analysisReportMod): void |
| `pathReport` | [`PathReportSimulationEngine2`](../../doc/models/path-report-simulation-engine-2.md) | Required | Forward looking estimates of likely portfolios,                     wealth, withdrawals, and taxes | getPathReport(): PathReportSimulationEngine2 | setPathReport(PathReportSimulationEngine2 pathReport): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoeSimulationEngineResponseBodyBuilder;
use GoeapiLib\Models\Builders\AnalysisReport1Builder;
use GoeapiLib\Models\Builders\ExpectedTaxesForCurrentYear2Builder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\ProposedTradesCurrentYear2Builder;
use GoeapiLib\Models\Builders\EndOfCurrentYearBuilder;
use GoeapiLib\Models\Builders\AccountResponseBuilder;
use GoeapiLib\Models\Builders\TradeBuilder;
use GoeapiLib\Models\Builders\TodayBuilder;
use GoeapiLib\Models\Builders\PathReportSimulationEngine2Builder;
use GoeapiLib\Models\Builders\RmdAmountBuilder;

$goeSimulationEngineResponseBody = GoeSimulationEngineResponseBodyBuilder::init(
    AnalysisReport1Builder::init(
        'NA',
        0.6504,
        ExpectedTaxesForCurrentYear2Builder::init(
            0,
            0,
            0,
            0,
            0.15,
            0.15,
            0.15,
            0.15
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        false,
        false,
        ApiHelper::deserialize('{"D":0.0,"F":30000.0,"T":121043}'),
        ProposedTradesCurrentYear2Builder::init(
            EndOfCurrentYearBuilder::init(
                [
                    AccountResponseBuilder::init(
                        'T',
                        [
                            TradeBuilder::init(
                                'S',
                                'CASH',
                                'cusip4',
                                29178,
                                10748.399065,
                                ''
                            )
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build()
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            TodayBuilder::init(
                [
                    AccountResponseBuilder::init(
                        'T',
                        [
                            TradeBuilder::init(
                                'S',
                                'CASH',
                                'cusip4',
                                29178,
                                10748.399065,
                                ''
                            )
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build()
                        ]
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        10
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    '',
    PathReportSimulationEngine2Builder::init(
        0,
        ApiHelper::deserialize('{"expected":221160.0,"optimistic":240110.0,"pessimistic":204004.0}'),
        0,
        121.5,
        2,
        16,
        [
            RmdAmountBuilder::init(
                127.8,
                'memberId8'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ],
        [
            RmdAmountBuilder::init(
                87.4,
                'memberId8'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ],
        ApiHelper::deserialize('{"D":0.0,"F":0.0,"T":0.0}')
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

