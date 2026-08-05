
# Proposed Trades Current Year Info 2

Details of trade as of today i.e., current date & end of the year

*This model accepts additional fields of type array.*

## Structure

`ProposedTradesCurrentYearInfo2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `endOfCurrentYear` | [`GoeToEndOfCurrentYear`](../../doc/models/goe-to-end-of-current-year.md) | Required | - | getEndOfCurrentYear(): GoeToEndOfCurrentYear | setEndOfCurrentYear(GoeToEndOfCurrentYear endOfCurrentYear): void |
| `today` | [`TodayTradesInfo`](../../doc/models/today-trades-info.md) | Required | - | getToday(): TodayTradesInfo | setToday(TodayTradesInfo today): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\ProposedTradesCurrentYearInfo2Builder;
use GoeapiLib\Models\Builders\GoeToEndOfCurrentYearBuilder;
use GoeapiLib\Models\Builders\GoeToAccountResponseBuilder;
use GoeapiLib\Models\Builders\TradeInfoBuilder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\TodayTradesInfoBuilder;

$proposedTradesCurrentYearInfo2 = ProposedTradesCurrentYearInfo2Builder::init(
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
    ->build();
```

