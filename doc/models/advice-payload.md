
# Advice Payload

*This model accepts additional fields of type array.*

## Structure

`AdvicePayload`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `completelyTraded` | [`?(CompletelyTradedEntry[])`](../../doc/models/completely-traded-entry.md) | Optional | Provides a list of Advice IDs and the corresponding timestamp of all API responses that have been fully traded,             where the entire portfolio recommendation was implemented. | getCompletelyTraded(): ?array | setCompletelyTraded(?array completelyTraded): void |
| `partiallyTraded` | [`?(PartiallyTradedEntry[])`](../../doc/models/partially-traded-entry.md) | Optional | Provides a list of Advice IDs and the corresponding timestamp of all API responses that have been partially traded. | getPartiallyTraded(): ?array | setPartiallyTraded(?array partiallyTraded): void |
| `finalProposal` | [`?(FinalProposalEntry[])`](../../doc/models/final-proposal-entry.md) | Optional | Provides a list of Advice IDs and the corresponding timestamp of all API responses that have been approved, but not yet traded. | getFinalProposal(): ?array | setFinalProposal(?array finalProposal): void |
| `draft` | [`?(DraftEntry[])`](../../doc/models/draft-entry.md) | Optional | Provides a list of Advice IDs of all API responses that have not been approved or traded. | getDraft(): ?array | setDraft(?array draft): void |
| `test` | [`?(TestEntry[])`](../../doc/models/test-entry.md) | Optional | Provides a list of Advice IDs and the corresponding timestamp of all API responses that have been used with test data.             Advice IDs provided in this list were not used in real world situations, purely for testing purposes. | getTest(): ?array | setTest(?array test): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\AdvicePayloadBuilder;
use GoeapiLib\Models\Builders\CompletelyTradedEntryBuilder;
use GoeapiLib\ApiHelper;
use GoeapiLib\Models\Builders\PartiallyTradedEntryBuilder;
use GoeapiLib\Models\Builders\FinalProposalEntryBuilder;
use GoeapiLib\Models\Builders\DraftEntryBuilder;
use GoeapiLib\Models\Builders\TestEntryBuilder;

$advicePayload = AdvicePayloadBuilder::init()
    ->completelyTraded(
        [
            CompletelyTradedEntryBuilder::init(
                [
                    '68cb7e2eb6434ec5aeb0e7d721e48e9e'
                ],
                '20250722T145113Z'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build(),
            CompletelyTradedEntryBuilder::init(
                [
                    'd9b057db6c3c4814968edfa1708f3924',
                    '5ede8559226b4b688c654aac75a59a12',
                    'ca646c91dcee4ff58ce2a989f0240451'
                ],
                '20250722T145113Z'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->partiallyTraded(
        [
            null,
            PartiallyTradedEntryBuilder::init(
                null,
                null
            )->build(),
            PartiallyTradedEntryBuilder::init(
                null,
                null
            )->build()
        ]
    )
    ->finalProposal(
        [
            null,
            FinalProposalEntryBuilder::init(
                null,
                null
            )->build()
        ]
    )
    ->draft(
        [
            DraftEntryBuilder::init(
                '0b0d0b9afa5940a188ff6c1f65b887f9'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->test(
        [
            TestEntryBuilder::init(
                [
                    '4c5c903f955d402f9cb0aa5029c60267',
                    'test999-888888'
                ],
                '20251130T145113Z'
            )
                ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
                ->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

