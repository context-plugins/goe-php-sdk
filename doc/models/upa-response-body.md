
# Upa Response Body

*This model accepts additional fields of type array.*

## Structure

`UpaResponseBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `analysisReport` | [`UpaAnalysisReport1`](../../doc/models/upa-analysis-report-1.md) | Required | <b>For the Original Plan:</b><br>            GOE’s outputs including probability, portfolio advice, etc. | getAnalysisReport(): UpaAnalysisReport1 | setAnalysisReport(UpaAnalysisReport1 analysisReport): void |
| `pathReport` | [`UpaPathReport1`](../../doc/models/upa-path-report-1.md) | Required | <b>For the Original Plan:</b>            GOE’s outputs including estimated portfolio path, wealth path, etc. | getPathReport(): UpaPathReport1 | setPathReport(UpaPathReport1 pathReport): void |
| `analysisReportMod` | [`UpaAnalysisReportMod1`](../../doc/models/upa-analysis-report-mod-1.md) | Required | <b>For the modified Plan:</b><br>            GOE’s outputs including probability, portfolio advice, etc. | getAnalysisReportMod(): UpaAnalysisReportMod1 | setAnalysisReportMod(UpaAnalysisReportMod1 analysisReportMod): void |
| `pathReportMod` | [`UpaPathReportMod1`](../../doc/models/upa-path-report-mod-1.md) | Required | <b>For the Modified Plan:</b><br>            GOE’s outputs including estimated portfolio path, wealth path, etc. | getPathReportMod(): UpaPathReportMod1 | setPathReportMod(UpaPathReportMod1 pathReportMod): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\UpaResponseBodyBuilder;
use GoeapiLib\Models\Builders\UpaAnalysisReport1Builder;
use GoeapiLib\Models\Builders\CashflowRecommendation1Builder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\UpaPathReport1Builder;
use GoeapiLib\Models\Builders\UpaAnalysisReportMod1Builder;
use GoeapiLib\Models\Builders\UpaGoalResponseBuilder;
use GoeapiLib\Models\Priority3;
use GoeapiLib\Models\Builders\UpaPathReportMod1Builder;

$upaResponseBody = UpaResponseBodyBuilder::init(
    UpaAnalysisReport1Builder::init(
        6,
        false,
        false,
        38859,
        CashflowRecommendation1Builder::init(
            0.0,
            2503,
            '01-01-2022',
            '01-01-2036',
            0.85
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        'NA'
    )
        ->currentGoalProbability(10000)
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    UpaPathReport1Builder::init(
        [
            123,
            124,
            125
        ]
    )
        ->wealthPath(
            [
                195.65,
                195.66
            ]
        )
        ->worstCasePath(
            [
                182.68
            ]
        )
        ->bestCasePath(
            [
                238.1,
                238.09,
                238.08
            ]
        )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    UpaAnalysisReportMod1Builder::init(
        6,
        false,
        false,
        38859,
        CashflowRecommendation1Builder::init(
            0.0,
            2503,
            '01-01-2022',
            '01-01-2036',
            0.85
        )
            ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
            ->build(),
        'NA',
        [
            UpaGoalResponseBuilder::init(
                'Goal1',
                [
                    179.05
                ],
                '01-01-2021',
                '01-01-2031',
                Priority3::DREAM,
                [
                    72.68,
                    72.69
                ]
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ],
        'To meet all goals optimally as per their assigned priorities Goal1 has been reduced by 100.0%, Goal2 has been reduced by 50.0% of its original value. The allocated portfolio has an 94.316% probability of meeting the modified goals'
    )
        ->currentGoalProbability(10000)
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build(),
    UpaPathReportMod1Builder::init()
        ->portfolioPath(
            [
                233,
                234,
                235
            ]
        )
        ->wealthPath(
            [
                223.59
            ]
        )
        ->worstCasePath(
            [
                210.62,
                210.63,
                210.64
            ]
        )
        ->bestCasePath(
            [
                198.16,
                198.17,
                198.18
            ]
        )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

