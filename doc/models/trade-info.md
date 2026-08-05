
# Trade Info

*This model accepts additional fields of type array.*

## Structure

`TradeInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `direction` | `string` | Required | “S” indicates sale of the asset while “B” indicated purchase | getDirection(): string | setDirection(string direction): void |
| `symbol` | `string` | Required | Identifier associated with an asset class | getSymbol(): string | setSymbol(string symbol): void |
| `cusip` | `string` | Required | Cusip associated with an asset class | getCusip(): string | setCusip(string cusip): void |
| `quantity` | `float` | Required | Refers to the amount of sell associated with a trade | getQuantity(): float | setQuantity(float quantity): void |
| `amount` | `float` | Required | Refers to the amount of buy associated with a trade | getAmount(): float | setAmount(float amount): void |
| `phase` | `string` | Required | “Rebalance” refers to trades required to move from one portfolio to another.             “Withdrawal” refers to trades needed to withdraw a goal amount | getPhase(): string | setPhase(string phase): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\TradeInfoBuilder;
use GoeapiLib\ApiHelper;

$tradeInfo = TradeInfoBuilder::init(
    'S',
    'CASH',
    'cusip4',
    29178,
    10748.399065,
    'phase8'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

