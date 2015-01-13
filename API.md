# Index
This API exists to document all of the (stable) available PHP functions/methods for a GetSimple site admin. These methods can be used for a greater degree of flexibility in configuring and displaying your catalog.

# This API is for v0.4~

If you see a method in the source code that is not documented here, please refrain from using it in your code. Undocumented methods are subject to change.

* [General](#general)
* [Categories](#categories)
  * [Getting categories](#getting-categories)
  * [Displaying categories](#displaying-categories)
* [Products](#products)
  * [Getting products](#getting-products)
  * [Displaying products](#displaying-products)

# General
## Get the URL of the catalog
```php
catalog_get_url()
```

Returns URL path of the catalog.

## Get the current page type
```php
catalog_get_page_type()
```

Returns current type of page (`home`, `category`, `product`, `search`).

## Get the current (catalog) page slug
```php
catalog_get_page_slug()
```

Returns current slug from within the catalog. If it is a category or product, it returns the respective slug of that item.

## Get breadcrumbs
```php
catalog_get_breadcrumbs([$type, $slug])
```

Returns an `Array` of breadcrumbs. If `$type` and `$slug` are left unspecified, it returns the breadcrumbs to the current page.

@param | type | optional | description
---|:---:|:---:|---
`$type` | `String` | true | Page type (see `catalog_get_page_type()`)
`$slug` | `String` | true | Page slug (see `catalog_get_page_slug()`)

## Output breadcrumb trail
```php
catalog_output_breadcrumbs([$delimiter, $type, $slug])
```

Returns a string (formatted HTML output) corresponding to the breadcrumb trail. A series of HTML links, delimited by a specified delimiter.

@param | type | optional | description
---|:---:|:---:|---
`$delimiter` | `String` | true | String that sits between the links. Default is `>`
`$type` | `String` | true | Page type (see `catalog_get_page_type()`)
`$slug` | `String` | true | Page slug (see `catalog_get_page_slug()`)

# Categories
## Get a category's url
```php
catalog_get_category_url($slug)
```

Returns a given category's url.

@param | type | optional | description
---|:---:|:---:|---
`$slug` | `String` | false | Slug of the desired category

### Example

```php
// get categories sorted by ascending title
$categories = catalog_get_categories('title', 'asc');
```

## Getting an individual category
```php
catalog_get_category($slug)
```

Get an individual category. Returns a `CatalogCategory` object.

@param | type | optional | description
---|:---:|:---:|---
`$slug` | `String` |  | ID for the category (can be seen in administration panel)

## Displaying categories
The `catalog_get_categories()` and `catalog_get_category()` methods provide category objects that can be used for displaying specific information about a category. Below are the available methods for an individual category object.

### get()
```php
$category->get($field)
```

Get a field from a category. Returns a `String` corresponding to the field's data if the field exists, and `NULL` if it does not.

@param | type | optional | description
---|:---:|:---:|---
`$field` | `String` |  | Field id for the category. Available fields are `slug`, `url`, `image` and `description`.

#### Example
```php
// display links to categories
$categories = catalog_get_categories(/* */);

echo '<ul>';

foreach ($categories as $category) {
  echo '<li><a href="' . $category->get('url') . '">' . $category->getField('title') . '</a></li>';
}

echo '</ul>';
```

# Products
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
The `catalog_get_product()` function provides a product object that can be used for displaying specific information about a product. Below are the available methods for an individual product object.

### getField()
```php
$product->get($field)
```

Get a field from a product. Returns a `String` corresponding to the field's data if the field exists, and `NULL` if it does not.

@param | type | optional | description
---|:---:|:---:|---
`$field` | `String` |  | Field id for the product. Fields are defined by the admin in the **Options** ->  **Custom Fields**. *Note*: the name `url` is a reserved field name, so do not name a custom field `url`.

#### Example
```php
echo 'Price: £' + $product->get('price'); // e.g. "Price: £20.00"

foreach ($product->get('categories') as $slug) {
  $category = catalog_get_category($slug);
  /* display category information */
}
```