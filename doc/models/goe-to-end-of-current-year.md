
# Goe to End of Current Year

*This model accepts additional fields of type array.*

## Structure

`GoeToEndOfCurrentYear`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accounts` | [`GoeToAccountResponse[]`](../../doc/models/goe-to-account-response.md) | Required | - | getAccounts(): array | setAccounts(array accounts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoeToEndOfCurrentYearBuilder;
use GoeapiLib\Models\Builders\GoeToAccountResponseBuilder;
use GoeapiLib\Models\Builders\TradeInfoBuilder;
use GoeapiLib\ApiHelper;

$goeToEndOfCurrentYear = GoeToEndOfCurrentYearBuilder::init(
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
    ->build();
```

