
# Cashflow Object Type

Mandatory if cashflow list if defined.

*This model accepts additional fields of type array.*

## Enumeration

`CashflowObjectType`

## Fields

| Name |
|  --- |
| `CONTRIBUTION` |
| `GOAL` |
| `OTHER_INCOME` |
| `SOCIAL_SECURITY` |
| `BEQUEST` |

## Example

```php
use GoeapiLib\Models\CashflowObjectType;

$cashflowObjectType = CashflowObjectType::SOCIAL_SECURITY;
```

