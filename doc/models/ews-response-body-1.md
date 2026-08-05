
# Ews Response Body 1

Main response payload

*This model accepts additional fields of type array.*

## Structure

`EwsResponseBody1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalResponseList` | [`EwsGoalResponseItem[]`](../../doc/models/ews-goal-response-item.md) | Required | List of all goal-level results | getGoalResponseList(): array | setGoalResponseList(array goalResponseList): void |
| `accountResponseList` | [`EwsAccountResponseItem[]`](../../doc/models/ews-account-response-item.md) | Required | Account-level allocation results. | getAccountResponseList(): array | setAccountResponseList(array accountResponseList): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\EwsResponseBody1Builder;
use GoeapiLib\Models\Builders\EwsGoalResponseItemBuilder;
use GoeapiLib\Models\Builders\EwsSeriesValueBuilder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Fundedstatus;
use GoeapiLib\Models\Builders\EwsAccountResponseItemBuilder;
use GoeapiLib\Models\Builders\EwsGoalSplitInfusionItemBuilder;
use GoeapiLib\Models\Builders\EwsGoalSplitLumpsumItemBuilder;

$ewsResponseBody1 = EwsResponseBody1Builder::init(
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
    ->build();
```

