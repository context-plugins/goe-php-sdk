
# Completely Traded Entry

*This model accepts additional fields of type array.*

## Structure

`CompletelyTradedEntry`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `adviceId` | string\|string[] | Required | This is a container for any-of cases. | getAdviceId(): | setAdviceId( adviceId): void |
| `date` | string\|string[] | Required | This is a container for any-of cases. | getDate(): | setDate( date): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\CompletelyTradedEntryBuilder;
use GoeapiLib\ApiHelper;

$completelyTradedEntry = CompletelyTradedEntryBuilder::init(
    'String5',
    'String1'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

