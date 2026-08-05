
# Proposed Trades Current Year 2

Details of trade as of today i.e., current date & end of the year

*This model accepts additional fields of type array.*

## Structure

`ProposedTradesCurrentYear2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `endOfCurrentYear` | [`EndOfCurrentYear`](../../doc/models/end-of-current-year.md) | Required | - | getEndOfCurrentYear(): EndOfCurrentYear | setEndOfCurrentYear(EndOfCurrentYear endOfCurrentYear): void |
| `today` | [`Today`](../../doc/models/today.md) | Required | - | getToday(): Today | setToday(Today today): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\ProposedTradesCurrentYear2Builder;
use GoeapiLib\Models\Builders\EndOfCurrentYearBuilder;
use GoeapiLib\Models\Builders\AccountResponseBuilder;
use GoeapiLib\Models\Builders\TradeBuilder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\TodayBuilder;

$proposedTradesCurrentYear2 = ProposedTradesCurrentYear2Builder::init(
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
    ->build();
```

