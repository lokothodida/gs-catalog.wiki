# Index
This API exists to document all of the (stable) available PHP functions/methods for a GetSimple site admin. These methods can be used for a greater degree of flexibility in configuring and displaying your catalog.

If you see a method in the source code that is not documented here, please refrain from using it in your code. Undocumented methods are subject to change.

* [General](#general)
* [Categories](#categories)
  * [Getting categories](#getting-categories)
  * [Displaying categories](#displaying-categories)
* [Products](#products)
  * [Getting products](#getting-products)
  * [Displaying products](#displaying-products)

## General
### Showing the catalog
```php
catalog_show()
```

## Categories
### Getting categories
```php
catalog_get_categories([$order, ])
```
@param | type | optional | description
---|:---:|:---:|---
`$order` | `String` | true |

## Products
### Getting products
```php
catalog_get_products($category [, $order])
```
@param | type | optional | description
---|:---:|:---:|---
`$category` | `String` |  | category id/slug
`$order` | `String` | true |

## 