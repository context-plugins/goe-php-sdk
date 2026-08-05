
# Annuities Response Model

*This model accepts additional fields of type array.*

## Structure

`AnnuitiesResponseModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | - | getStatusCode(): int | setStatusCode(int statusCode): void |
| `message` | `string` | Required | - | getMessage(): string | setMessage(string message): void |
| `adviceId` | `string` | Required | Unique identifier for each response. The ID can be used as an input in the /api/goe-api/advice-status API request. | getAdviceId(): string | setAdviceId(string adviceId): void |
| `body` | [`GoeWithAnnuitiesOutputModel`](../../doc/models/goe-with-annuities-output-model.md) | Required | - | getBody(): GoeWithAnnuitiesOutputModel | setBody(GoeWithAnnuitiesOutputModel body): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\AnnuitiesResponseModelBuilder;
use GoeapiLib\Models\Builders\GoeWithAnnuitiesOutputModelBuilder;
use GoeapiLib\ApiHelper;

$annuitiesResponseModel = AnnuitiesResponseModelBuilder::init(
    200,
    'Success',
    'adviceID0',
    GoeWithAnnuitiesOutputModelBuilder::init(
        60000,
        50000,
        75000,
        2000,
        2000,
        10000,
        1000,
        20000,
        8,
        0.8513,
        60000,
        10000,
        2000,
        500,
        300,
        6000,
        3600,
        '67',
        10000,
        15000,
        [
            5,
            5,
            5,
            3,
            1
        ],
        [
            921537,
            942172.9,
            963270.91
        ]
    )
        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
        ->build()
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

