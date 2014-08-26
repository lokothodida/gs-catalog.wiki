# Index

All options can be found in the Administration Panel by clicking on the **Catalog** tab. The full API of available methods can be found [here](API).

`[screenshot]`

* [Categories](#categories)
* [Products](#products)
* [Cart](#cart)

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

## Custom product templates

## Displaying products outside of the catalog

# Cart

