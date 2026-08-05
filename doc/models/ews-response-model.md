
# Ews Response Model

*This model accepts additional fields of type array.*

## Structure

`EwsResponseModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `statusCode` | `int` | Required | Status code for the response. | getStatusCode(): int | setStatusCode(int statusCode): void |
| `message` | `string` | Required | Returns appropriate message for each status code. | getMessage(): string | setMessage(string message): void |
| `body` | [`EwsResponseBody1`](../../doc/models/ews-response-body-1.md) | Required | Main response payload | getBody(): EwsResponseBody1 | setBody(EwsResponseBody1 body): void |
| `adviceId` | `string` | Required | Unique identifier for each response. The ID can be used as an input in the /api/goe-api/advice-status API request. | getAdviceId(): string | setAdviceId(string adviceId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EwsResponseModelBuilder;
use GoeapiLib\Models\Builders\EwsResponseBody1Builder;
use GoeapiLib\Models\Builders\EwsGoalResponseItemBuilder;
use GoeapiLib\Models\Builders\EwsSeriesValueBuilder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Fundedstatus;
use GoeapiLib\Models\Builders\EwsAccountResponseItemBuilder;
use GoeapiLib\Models\Builders\EwsGoalSplitInfusionItemBuilder;
use GoeapiLib\Models\Builders\EwsGoalSplitLumpsumItemBuilder;

$ewsResponseModel = EwsResponseModelBuilder::init(
    130,
    'message6',
    EwsResponseBody1Builder::init(
        [
            EwsGoalResponseItemBuilder::init(
                'goalId8',
                90.22,
                [
                    EwsSeriesValueBuilder::init(
                        7.58
                    )
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ],
                2,
                197.04,
                Fundedstatus::FUNDED
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ],
        [
            EwsAccountResponseItemBuilder::init(
                'investmentId2',
                [
                    EwsGoalSplitInfusionItemBuilder::init(
                        'goalId8',
                        [
                            EwsSeriesValueBuilder::init(
                                150.28
                            )
                                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                                ->build()
                        ]
                    )
                        ->firstContributionDate('firstContributionDate0')
                        ->firstContributionAmount(44)
                        ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                        ->build()
                ],
                [
                    EwsGoalSplitLumpsumItemBuilder::init(
                        'goalId0',
                        109.98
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
        ->build(),
    'adviceID2'
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

