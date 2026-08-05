
# Goe Simulation Engine Output Model

*This model accepts additional fields of type array.*

## Structure

`GoeSimulationEngineOutputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | Status code for the response. | getStatusCode(): int | setStatusCode(int statusCode): void |
| `message` | `string` | Required | Returns appropriate message for each status code. | getMessage(): string | setMessage(string message): void |
| `adviceId` | `string` | Required | Unique identifier for each response. The ID can be used as an input in the /api/goe-api/advice-status API request. | getAdviceId(): string | setAdviceId(string adviceId): void |
| `body` | [`GoeSimulationEngineResponseBody`](../../doc/models/goe-simulation-engine-response-body.md) | Required | - | getBody(): GoeSimulationEngineResponseBody | setBody(GoeSimulationEngineResponseBody body): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoeSimulationEngineOutputModelBuilder;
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

$goeSimulationEngineOutputModel = GoeSimulationEngineOutputModelBuilder::init(
    200,
    'Success',
    'adviceID0',
    GoeSimulationEngineResponseBodyBuilder::init(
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
        ->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

