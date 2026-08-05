
# Riskprofile

The risk tolerance profile selected by the user. This is defined at the user level, not per goal.

*This model accepts additional fields of type array.*

## Enumeration

`Riskprofile`

## Fields

| Name |
|  --- |
| `CONSERVATIVE` |
| `MODERATE` |
| `AGGRESSIVE` |

## Example

```php
use GoeapiLib\Models\Riskprofile;

$riskprofile = Riskprofile::CONSERVATIVE;
```

