
# Draft Entry

*This model accepts additional fields of type array.*

## Structure

`DraftEntry`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `adviceId` | string\|string[] | Required | This is a container for any-of cases. | getAdviceId(): | setAdviceId( adviceId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\DraftEntryBuilder;
use GoeapiLib\ApiHelper;

$draftEntry = DraftEntryBuilder::init(
    'String1'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

