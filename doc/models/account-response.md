
# Account Response

*This model accepts additional fields of type array.*

## Structure

`AccountResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountId` | `string` | Required | Identifier of an taxabilityType – as described in the request payload | getAccountId(): string | setAccountId(string accountId): void |
| `trades` | [`Trade[]`](../../doc/models/trade.md) | Required | Trades for current date - “today” & end of the current year – “endOfCurrentYear”<br>                    Note: <br>                    On current date, the trade type will always be “rebalancing” – if the portfolio is changed.                     For end of the year, the trade type will always be “withdrawal” | getTrades(): array | setTrades(array trades): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\AccountResponseBuilder;
use GoeapiLib\Models\Builders\TradeBuilder;
use GoeapiLib\ApiHelper;

$accountResponse = AccountResponseBuilder::init(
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
    ->build();
```

