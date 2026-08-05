
# Goal Calculator Response Body Model

*This model accepts additional fields of type array.*

## Structure

`GoalCalculatorResponseBodyModel`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `goalAmt` | `float` | Required | - | getGoalAmt(): float | setGoalAmt(float goalAmt): void |
| `infusions` | `float[]` | Required | - | getInfusions(): array | setInfusions(array infusions): void |
| `cashflow` | [`?(CashFlowDict[])`](../../doc/models/cash-flow-dict.md) | Optional | - | getCashflow(): ?array | setCashflow(?array cashflow): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\GoalCalculatorResponseBodyModelBuilder;
use GoeapiLib\Models\Builders\CashFlowDictBuilder;
use GoeapiLib\ApiHelper;

$goalCalculatorResponseBodyModel = GoalCalculatorResponseBodyModelBuilder::init(
    97.48,
    [
        0,
        4000,
        4000,
        -477921,
        -477921
    ]
)
    ->cashflow(
        [
            null,
            CashFlowDictBuilder::init(
                '',
                0.0
            )->build()
        ]
    )
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

