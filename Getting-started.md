## Installation
1. Download the `catalog.php` file and `/catalog` folder.
2. Upload the above files to your `/plugins` folder of your GetSimple installation.
3. From the GetSimple Administration Panel, go to **Plugins** and enable the **Catalog** plugin. You will then get a **Catalog** tab in your Admin Panel.

## Configuration
### Landing page
By default, the slug/url for accessing the catalog from the front end is simply `catalog` (e.g. `yoursite/catalog` (with pretty URLs enabled) or `yoursite/index.php?id=catalog`). For you to change this, go to the **Catalog** tab and change the `Page Slug (URL)`.

`[screenshot]`

Note that if you create a page with the same slug, that page's content will take precedence over the catalog, so keep the catalog's slug unique.

### Adding categories
Go to the **Categories** link on the side panel to open up the **Categories** page. Click the *Create* button to create a new catagory, and fill in the relevant details.

`[screenshot]`

### Adding products
Go to the **Products** link on the side panel to open up the **Products** page. Click the *Create* button to add a new product, and fill in the relevant details.

`[screenshot]`

An item can be a member of 0 or more categories.

### Configure Settings
#### Main
#### Theme
#### Fields
#### Cart
`[to be added]`

## Viewing the catalog
### Main page
The main catalog can be publicly accessed by the link `[SITEURL]/[catalog-slug]`. A link to this page is available from the Overview section in the Catalog administration panel.

### Categories
Category links are of the form `[CATALOG-URL]/category/[category-slug]` (or `[CATALOG-URL]/category/[INT]` if slugs are disabled in the settings).

### Products
Product links are of the form `[CATALOG-URL]/product/[product-slug]` (or `[CATALOG-URL]/product/[INT]` if slugs are disabled in the settings).

### Search
The internal search (if enabled in settings) is available via `[CATALOG-URL]/search`.