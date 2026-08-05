
# Risk Profile 5

Defines the user’s risk profile – does not vary by goal for each investor.             On a default basis, GOE is configured for three Risk Profile levels, but it can be customized for up to five levels.             Note that Risk Profiles are mapped to portfolio access.This is nullable and non mandatory if useCapsAndFloors is true

*This model accepts additional fields of type array.*

## Enumeration

`RiskProfile5`

## Fields

| Name |
|  --- |
| `CONSERVATIVE` |
| `MODERATE` |
| `AGGRESSIVE` |

## Example

```php
use GoeapiLib\Models\RiskProfile5;

$riskProfile5 = RiskProfile5::MODERATE;
```

