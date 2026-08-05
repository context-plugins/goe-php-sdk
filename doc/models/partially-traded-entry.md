
# Partially Traded Entry

*This model accepts additional fields of type array.*

## Structure

`PartiallyTradedEntry`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `adviceId` | string\|string[] | Required | This is a container for any-of cases. | getAdviceId(): | setAdviceId( adviceId): void |
| `date` | DateTime\|DateTime[] | Required | This is a container for any-of cases. | getDate(): | setDate( date): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\PartiallyTradedEntryBuilder;
use GoeapiLib\Utils\DateTimeHelper;
use GoeapiLib\ApiHelper;

$partiallyTradedEntry = PartiallyTradedEntryBuilder::init(
    'String1',
    DateTimeHelper::fromSimpleDateRequired('2016-03-13')
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

