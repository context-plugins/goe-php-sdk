
# Policy Details

*This model accepts additional fields of type array.*

## Structure

`PolicyDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `participantType` | `?string` | Optional | This captures the underlying end-investor/participant type. | getParticipantType(): ?string | setParticipantType(?string participantType): void |
| `callType` | `?string` | Optional | This captures the underlying end investor/call type | getCallType(): ?string | setCallType(?string callType): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\PolicyDetailsBuilder;
use GoeapiLib\ApiHelper;

$policyDetails = PolicyDetailsBuilder::init()
    ->participantType('P12345')
    ->callType('Conversion')
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

