
# Category

*This model accepts additional fields of type array.*

## Structure

`Category`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `categoryName` | `string` | Required | Unique name assigned to an asset category in the portfolio | getCategoryName(): string | setCategoryName(string categoryName): void |
| `categoryId` | `string` | Required | Unique id assigned to an asset category in the portfolio | getCategoryId(): string | setCategoryId(string categoryId): void |
| `categoryPrice` | `float` | Required | Price of the security as on the date the request payload is generated.                         For “Cash”, the category Price is assumed to be 1 for the initial call.                         In case of multiple lots within the same category, the average price for the multiple lots is used. | getCategoryPrice(): float | setCategoryPrice(float categoryPrice): void |
| `quantity` | `float` | Required | Number of units of the underlying fund <br>                    Note: <br>                    Amount in a security = categoryPrice x quantity | getQuantity(): float | setQuantity(float quantity): void |
| `costBasis` | `float` | Required | The purchase price of the funds. In the case of multiple lots within the same category, the average cost price is used.                     This field is relevant for taxable accounts where gains are computed as following:<br>                    Capital Gains = Market Price - Cost Basis | getCostBasis(): float | setCostBasis(float costBasis): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example

```php
use GoeapiLib\Models\Builders\CategoryBuilder;
use GoeapiLib\ApiHelper;

$category = CategoryBuilder::init(
    'CASH',
    '10',
    1,
    200000,
    14589
)
    ->additionalProperty('exampleAdditionalProperty', ApiHelper::deserialize('{"key1":"val1","key2":"val2"}'))
    ->build();
```

