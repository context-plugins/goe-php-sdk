
# Advice Lookup Request

*This model accepts additional fields of type array.*

## Structure

`AdviceLookupRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `adviceId` | `string` | Required | The system-generated unique identifier for a historical API request. Supplying this value retrieves the details of the corresponding advice interaction, including the request payload, response, user email, API endpoint, and timestamp. | getAdviceId(): string | setAdviceId(string adviceId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\AdviceLookupRequestBuilder;
use GoeapiLib\ApiHelper;

$adviceLookupRequest = AdviceLookupRequestBuilder::init(
    'e0623d22d2d843ee94634438e64375b4'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

