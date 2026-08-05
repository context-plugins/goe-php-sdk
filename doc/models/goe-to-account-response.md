
# Goe to Account Response

*This model accepts additional fields of type array.*

## Structure

`GoeToAccountResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accountId` | `string` | Required | Identifier of an taxabilityType – as described in the request payload | getAccountId(): string | setAccountId(string accountId): void |
| `trades` | [`TradeInfo[]`](../../doc/models/trade-info.md) | Required | Trades for current date - “today” & end of the current year – “endOfCurrentYear”  <br>                    Note:   <br>                    On current date, the trade type will always be “rebalancing” – if the portfolio is changed.                     For end of the year, the trade type will always be “withdrawal” | getTrades(): array | setTrades(array trades): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoeToAccountResponseBuilder;
use GoeapiLib\Models\Builders\TradeInfoBuilder;
use GoeapiLib\ApiHelper;

$goeToAccountResponse = GoeToAccountResponseBuilder::init(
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
    ->build();
```

