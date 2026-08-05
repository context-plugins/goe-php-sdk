
# Goe for Taxes Output Model

*This model accepts additional fields of type array.*

## Structure

`GoeForTaxesOutputModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | Status code for the response. | getStatusCode(): int | setStatusCode(int statusCode): void |
| `message` | `string` | Required | Returns appropriate message for each status code. | getMessage(): string | setMessage(string message): void |
| `adviceId` | `string` | Required | Unique identifier for each response. The ID can be used as an input in the /api/goe-api/advice-status API request. | getAdviceId(): string | setAdviceId(string adviceId): void |
| `body` | [`GoeForTaxesResponseBody`](../../doc/models/goe-for-taxes-response-body.md) | Required | - | getBody(): GoeForTaxesResponseBody | setBody(GoeForTaxesResponseBody body): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoeForTaxesOutputModelBuilder;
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

$goeForTaxesOutputModel = GoeForTaxesOutputModelBuilder::init(
    200,
    'Success',
    'adviceID0',
    GoeForTaxesResponseBodyBuilder::init(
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
        ->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

