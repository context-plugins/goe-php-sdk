
# Ews Series Value

*This model accepts additional fields of type array.*

## Structure

`EwsSeriesValue`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `value` | `float` | Required | Cashflow amount<br><br>**Constraints**: `>= 0` | getValue(): float | setValue(float value): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EwsSeriesValueBuilder;
use GoeapiLib\ApiHelper;

$ewsSeriesValue = EwsSeriesValueBuilder::init(
    202.9
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

