
# End of Current Year

*This model accepts additional fields of type array.*

## Structure

`EndOfCurrentYear`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accounts` | [`AccountResponse[]`](../../doc/models/account-response.md) | Required | - | getAccounts(): array | setAccounts(array accounts): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EndOfCurrentYearBuilder;
use GoeapiLib\Models\Builders\AccountResponseBuilder;
use GoeapiLib\Models\Builders\TradeBuilder;
use GoeapiLib\ApiHelper;

$endOfCurrentYear = EndOfCurrentYearBuilder::init(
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
    ->build();
```

