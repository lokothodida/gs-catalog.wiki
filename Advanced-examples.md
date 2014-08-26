# Index

All options can be found in the Administration Panel by clicking on the **Catalog** tab. The full API of available methods can be found [here](API).

`[screenshot]`
* [General](#general)
* [Categories](#categories)
* [Products](#products)
* [Cart](#cart)

# General
## Styling
You can modify the CSS of the catalog by going to **Options**, clicking *TEMPLATES* and going to *Header*.

`[screenshot]`

Within the `<style>` tags you can define your stylesheet. There is no set CSS template that you must follow, because you can define the markup for your catalog products yourself. The CSS in this section will affect all pages *inside* of the catalog.

# Categories
## Displaying categories outside of the catalog

You may want to display a list of the categories your catalog has, but outside of the catalog itself (e.g. in your navigation menu). Doing so is an easy task.

```php
// get the list of categories
$categories = catalog_get_categories();

// loop through each category and display the desired information
foreach ($categories as $category) {
  /* display desired information */
}
```

So if you wanted to show it inside of your GetSimple menu, you could do something like the following:

```phtml
<?php
  // get the categories
  $categories = catalog_get_categories();
?>
<ul class="navigation">
  <!--main navigation-->
  <?php get_navigation(); ?>

  <!--catalog navigation-->
  <li>Catalog
    <ul class="catalog">
      <?php foreach ($categories as $category) : ?>
      <li>
        <a href="<?php echo $category->getField('url'); ?>">
          <?php echo $category->getField('name'); ?>
        </a>
      </li>
      <?php endforeach; ?>
    </ul>
  </li>
</ul>
```
See the [API](API#displaying-categories) for further usage.

# Products
## Custom fields

The default fields available for your products may not be sufficient. You are able to add/remove the fields that you like by going to **Options** and clicking *CUSTOM FIELDS*.

`[screenshot]`

To add a field, simply click the *+* link. To remove a field, click the *-* link. Below are the settings:

property | description
---|---
`name` | name of the field (in slug form)
`label` | Label given to field in Admin panel
`type` | type of field (full list below)
`index` | whether or not the product is indexed by *i18n Search* (and hence shows up in its search results)
`default` | default data for this field

You have the following field types available:

type | in version | description
---|:---:|---
`text` | `0.1+` | regular input field
`number` | `0.1+` | numeric input field
`date` | --- | datepicker field
`image` | --- | select an image from the `/data/uploads` directory of your GetSimple installation
`textarea` | `0.1+` | regular textarea
`wysiwyg` | `0.1+` | A WYSIWYG editor for editing HTML content (like the normal page editor)
`codeeditor` | `0.1+` | A code editor with syntax highlighting for editing code-based content (like the theme editor)

A number of field names are reserved because they are used for certain functions (now or in the future). Do not use the below field names:
* `url`
* `name`
* `credate`
* `pubdate`
* `link`

## Custom product templates

If you want to modify the look of your products inside of the catalog, you can do so by navigating to **Options** and clicking *TEMPLATES*.

`[screenshot]`

The *Product* section affects how each individual product will be output on their own page, and the *Categories* section affects how each product will be shown when inside of a category.

```php
// sample product code
```

```php
// sample categories code
```

See the [API](API#displaying-products) for full documentation on the methods available.

## Displaying products outside of the catalog

Just as you can display categories outside of the catalog itself, you can also display products outside of the catalog as well. It is unadvised that you do this (as the catalog is designed specifically to handle all of your products!), but in the event that there is some specific feature that you need that cannot be integrated otherwise, here is how you do so:

```php
$category = /* category id */;
$products = catalog_get_products(array(
  'category' => $category
));
```

So for example, if you wanted a page that showed the newest items from your catalog, you could do the following on that page:

```php
$category = /* category id */;
$products = catalog_get_products(array(
  'category' => $category,
  'sortBy'   => 'credate'
  'ascDesc'  => 'desc',
  'max'      => 5,
));

foreach ($products as $product) {
  /* display relevant information */
}
```

See the [API](API#displaying-products) for further usage.

# Cart
`[to be added]`