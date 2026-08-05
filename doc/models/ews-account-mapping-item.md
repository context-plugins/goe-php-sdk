
# Ews Account Mapping Item

*This model accepts additional fields of type array.*

## Structure

`EwsAccountMappingItem`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `fundingSequence` | `int` | Required | Funding order for the mapped account within a goal.<br><br>**Constraints**: `>= 1` | getFundingSequence(): int | setFundingSequence(int fundingSequence): void |
| `accountId` | `string` | Required | Unique investment/account identifier used for goal funding. | getAccountId(): string | setAccountId(string accountId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EwsAccountMappingItemBuilder;
use GoeapiLib\ApiHelper;

$ewsAccountMappingItem = EwsAccountMappingItemBuilder::init(
    28,
    'accountId0'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

