
# Goal Calculator Goal Priority Attribute

Defines the importance a goal holds for a specific user. Order of priority is Need > Want > Wish > Dream          goalPriority can be from 1 to 4 levels. However, note that Goal priority defines the target probabilities and the loss threshold values.

*This model accepts additional fields of type array.*

## Enumeration

`GoalCalculatorGoalPriorityAttribute`

## Fields

| Name |
|  --- |
| `NEED` |
| `WANT` |
| `WISH` |
| `DREAM` |

## Example

```php
use GoeapiLib\Models\GoalCalculatorGoalPriorityAttribute;

$goalCalculatorGoalPriorityAttribute = GoalCalculatorGoalPriorityAttribute::NEED;
```

