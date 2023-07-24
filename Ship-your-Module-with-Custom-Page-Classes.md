A very common use case is that you want to store some data (pages) with your module. For example you want to create a blog module that enables the user to create blogposts or you want to create a shop module that enables the user to create products.

As of version 3.28 this has become a lot simpler: Just create a `/classes` folder in your module's root folder (eg `/site/modules/YourModule/classes`) and then make sure to `autoload` those files via RockMigrations pageClassLoader:

```php
  // /site/modules/Example.module.php
  public function init()
  {
    /** @var RockMigrations $rm */
    $rm = $this->wire->modules->get('RockMigrations');

    // watch this file for changes (triggers page reloads on file save)
    $rm->watch($this);

    // load all custom page classes from the /classes folder in this module
    // all custom page classes are using the "ExampleModule" namespace
    $rm->pageClassLoader(__DIR__ . "/classes", "ExampleModule");
  }

  public function migrate()
  {
    /** @var RockMigrations $rm */
    $rm = $this->wire->modules->get('RockMigrations');

    // in your migrate() method all new page classes will be available
    $root = $rm->createPage(
      template: RootPage::tpl,
      parent: 1,
      name: 'example-module',
      title: 'ExampleModule Root Page',
      status: ['hidden', 'locked']
    );
  }
```

Example of `/classes/RootPage.php` - note that we make this PageClass use the `MagicPage` trait so that it is automatically watched by RockMigrations. That means as soon as you change anything in your file RockMigrations will detect that change and run those migrations for you!

```php
<?php

namespace ExampleModule;

use ProcessWire\Page;
use RockMigrations\MagicPage;

class RootPage extends Page
{
  use MagicPage;

  const tpl = "examplemodule_rootpage";

  public function migrate()
  {
    $rm = $this->rockmigrations();
    $rm->migrate([
      'fields' => [],
      'templates' => [
        self::tpl => [
          // your template settings go here
          // for example sort all children by id DESC
          'sortfield' => '-id',
        ],
      ],
    ]);
  }
}
```