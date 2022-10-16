A very common use case is that you want to store some data (pages) with your module. For example you want to save blog posts from your Blog-Module or you want to store products from your Products-Module.

The problem here is that you need a parent page and child pages, for example the parent page could have template `products` and the child pages could have the template `product`. Often these two templates are connected and depend on each other, so you need to control them from a separate place and not from within their own `migrate()` method. I'm always doing that from within the module's `migrate()` method that is also responsible for creating those two templates:

```php
// in Products.module.php

init() {
  /** @var RockMigrations $rm */
  $rm = $this->wire->modules->get('RockMigrations');
  $rm->watch($this);
  $rm->require(__DIR__."/classes"); // do a require_once for all files in classes folder
}

migrate() {
  /** @var RockMigrations $rm */
  $rm = $this->wire->modules->get('RockMigrations');
  $rm->migratePageClasses(__DIR__ . "/classes", "Products"); // 2nd param = namespace
  $rm->setParentChild(Products::tpl, Product::tpl);
}
```

And in Product.php:

```php
<?php

namespace Products;

use ProcessWire\Page;
use RockMigrations\MagicPage;

class Product extends Page
{
  use MagicPage;

  const tpl = Products::prefix . "product";

  // example onCreate method (optional)
  public function onCreate()
  {
    $this->status = 1; // auto-publish
    $this->name = $this->wire->pages->names()->uniqueRandomPageName();
  }

  public function migrate()
  {
    $rm = $this->rockmigrations();
    $rm->setTemplateData(self::tpl, [
      'noSettings' => true, // hide settings tab
      'fields' => [
        'title' => [
          'label' => 'Product Title',
        ],
      ],
      'pageClass' => '\Products\Product',
    ]);
  }
}
```

Because we are making the Product-Page a MagicPage it will automatically be watched for changes by RockMigrations and it will automatically trigger `migrate()` whenever the file is changed.