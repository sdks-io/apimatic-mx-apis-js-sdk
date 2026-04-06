
# Data Request

Contains a products array that specifies the products you want to aggregate.

*This model accepts additional fields of type unknown.*

## Structure

`DataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `products` | [`SupportedProduct[]`](../../doc/models/supported-product.md) | Required | Contains the products you want to aggregate upon a successful connection. For accepted products, see [Defining Products](/products/connectivity/overview/intro-to-unified-product-ordering/#defining-products). |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "products": [
    "investments"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

