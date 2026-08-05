
# Goe for Taxes Response Body

*This model accepts additional fields of type array.*

## Structure

`GoeForTaxesResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `analysisReport` | [`GoeToAnalysisReport2`](../../doc/models/goe-to-analysis-report-2.md) | Required | This section gives details of the GOE run for the original plan. | getAnalysisReport(): GoeToAnalysisReport2 | setAnalysisReport(GoeToAnalysisReport2 analysisReport): void |
| `analysisReportMod` | [`AnalysisReportMod1`](../../doc/models/analysis-report-mod-1.md) | Required | In the event the original plan doesn’t meet the desired probability (in line with the priority),                     the plan is modified by dropping less important goal – denoted by lower priority.-                     This section gives details of the GOE run for the modified plan.                     Please note that the modification of goals is driven by business logic. | getAnalysisReportMod(): AnalysisReportMod1 | setAnalysisReportMod(AnalysisReportMod1 analysisReportMod): void |
| `pathReport` | [`PathReportGoeForTaxes2`](../../doc/models/path-report-goe-for-taxes-2.md) | Required | Forward looking estimates of likely portfolios,                     wealth, withdrawals, and taxes | getPathReport(): PathReportGoeForTaxes2 | setPathReport(PathReportGoeForTaxes2 pathReport): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoeForTaxesResponseBodyBuilder;
use GoeapiLib\Models\Builders\GoeToAnalysisReport2Builder;
use GoeapiLib\Models\Builders\GoeToExpectedTaxesForCurrentYear2Builder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\ProposedTradesCurrentYearInfo2Builder;
use GoeapiLib\Models\Builders\GoeToEndOfCurrentYearBuilder;
use GoeapiLib\Models\Builders\GoeToAccountResponseBuilder;
use GoeapiLib\Models\Builders\TradeInfoBuilder;
use GoeapiLib\Models\Builders\TodayTradesInfoBuilder;
use GoeapiLib\Models\Builders\AnalysisReportMod1Builder;
use GoeapiLib\Models\Builders\GoalsResponseBuilder;
use GoeapiLib\Models\Builders\PathReportGoeForTaxes2Builder;
use GoeapiLib\Models\Builders\RmdAmountBuilder;

$goeForTaxesResponseBody = GoeForTaxesResponseBodyBuilder::init(
    GoeToAnalysisReport2Builder::init(
        'NA',
        0.6504,
        GoeToExpectedTaxesForCurrentYear2Builder::init(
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
        ApiHelper::deserialize('{"T":135040.0}'),
        ProposedTradesCurrentYearInfo2Builder::init(
            GoeToEndOfCurrentYearBuilder::init(
                [
                    GoeToAccountResponseBuilder::init(
                        'T',
                        [
                            TradeInfoBuilder::init(
                                'S',
                                'CASH',
                                'cusip4',
                                29178,
                                10748.399065,
                                'phase2'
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
            TodayTradesInfoBuilder::init(
                [
                    GoeToAccountResponseBuilder::init(
                        'T',
                        [
                            TradeInfoBuilder::init(
                                'S',
                                'CASH',
                                'cusip4',
                                29178,
                                10748.399065,
                                'phase2'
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
        16
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    AnalysisReportMod1Builder::init(
        [
            GoalsResponseBuilder::init(
                'Goal2',
                [
                    179.05
                ],
                '01-12-2023',
                '30-11-2025',
                [
                    72.68,
                    72.69
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    PathReportGoeForTaxes2Builder::init(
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

