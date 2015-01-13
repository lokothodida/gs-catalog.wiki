## THIS API IS DEPRECATED ##
This API is for the v0.2-v0.3 version of the Catalog plugin and exists for legacy reasons. To view the current API, go to [API](API).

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

# General

# Categories
## Getting categories
```php
catalog_get_categories([$sortBy, $ascDesc])
```

Returns an `Array` of `CatalogCategory` objects.

@param | type | optional | description
---|:---:|:---:|---
`$sortBy` | `String` | true | Field to order the categories by; either `title`, `id`, `category` or `description`; default is the same as the order shown in administration panel
`$ascDesc` | `String` | true | Ascending/descending order for `$sortBy`; either `asc` or `desc`

### Example

```php
// get categories sorted by ascending title
$categories = catalog_get_categories('title', 'asc');
```

## Getting an individual category
```php
catalog_get_category($id)
```

Get an individual category. Returns a `CatalogCategory` object.

@param | type | optional | description
---|:---:|:---:|---
`$id` | `String` |  | ID for the category (can be seen in administration panel)

## Displaying categories
The `catalog_get_categories()` and `catalog_get_category()` methods provide category objects that can be used for displaying specific information about a category. Below are the available methods for an individual category object.

### getField()
```php
$category->getField($field)
```

Get a field from a category. Returns a `String` corresponding to the field's data if the field exists, and `NULL` if it does not.

@param | type | optional | description
---|:---:|:---:|---
`$field` | `String` |  | Field id for the category. Available fields are `id`, `url`, `[to be added]`.

#### Example
```php
// display links to categories
$categories = catalog_get_categories(/* */);

echo '<ul>';

foreach ($categories as $category) {
  echo '<li><a href="' . $category->getField('url') . '">' . $category->getField('title') . '</a></li>';
}

echo '</ul>';
```

# Products
## Getting products
```php
catalog_get_products($options)
```

Returns an `Array` of `CatalogProduct` objects.

@param | type | optional | description
---|:---:|:---:|---
`$options` | `Array` | true | Further options for configuring the products; default `array()`

@options | type | optional | description
---|:---:|:---:|---
`category` | `String` | true | Category slug; if left empty, all categories will be searched
`order` | `Array` | true | Key => Value mapping of field to sort by and the order (example below)
`max` | `Integer` | true | Maximum number of products to show (leave empty to show all)

### Example
```php
// get the 5 newest products in your catalog
$options = array(
  'order' => array(
    'credate' => 'desc',
    // any other fields to sort by ...
  ),
  'max' => 5
);

$products = catalog_get_products($options);
```

## Getting an individual product
```php
catalog_get_product($id)
```

Get an individual product. Returns a `CatalogProduct` object.

@params | type | optional | description
---|:---:|:---:|---
`$id` | `String` |  | Product id

### Example
```php
$product = catalog_get_product(/* product id */);
```

## Displaying products
The `catalog_get_products()` and `catalog_get_product()` methods provide product objects that can be used for displaying specific information about a product. Below are the available methods for an individual product object.

### getField()
```php
$product->getField($field)
```

Get a field from a product. Returns a `String` corresponding to the field's data if the field exists, and `NULL` if it does not.

@param | type | optional | description
---|:---:|:---:|---
`$field` | `String` |  | Field id for the product. Fields are defined by the admin in the **Options** ->  **Custom Fields**. *Note*: the name `url` is a reserved field name, so do not name a custom field `url`.

#### Example
```php
echo 'Price: £' + $product->getField('price'); // e.g. "Price: £20.00"
```

### getCategories()
```php
$product->getCategories()
```

Get an `Array` of categories that the product belongs (category methods defined [here](#displaying-categories)).

#### Example
```php
foreach ($product->getCategories() as $category) {
  /* display category information */
}
```