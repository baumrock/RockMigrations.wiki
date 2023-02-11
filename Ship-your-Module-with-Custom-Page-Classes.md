A very common use case is that you want to store some data (pages) with your module. For example you want to create a blog module that enables the user to create blogposts or you want to create a shop module that enables the user to create products.

As of version 2.16.0 this has become a lot simpler: Just create a `/classes` folder in your module's root folder (eg `/site/modules/YourModule/classes`) and then make sure to `require` those files and to `migrate` all templates.

See this example of my CRM module:

```php
  // /site/modules/RockCRM.module.php
  public function init()
  {
    $this->wire('rockcrm', $this);
    /** @var RockMigrations $rm */
    $rm = $this->wire->modules->get('RockMigrations');

    // watch this file for changes (triggers page reloads on file save)
    $rm->watch($this);

    // load all pageclasses (so that all classes are ready to use)
    $rm->require(__DIR__ . "/classes");
  }

  public function migrate()
  {
    /** @var RockMigrations $rm */
    $rm = $this->wire->modules->get('RockMigrations');

    // this will create all templates for your pageclasses
    // you need to define the "tpl" constand for every file!
    // eg the file Invoice.php must have Invoice::tpl defined
    // the second parameter is the namespace, the third is the tag for all templates
    $rm->migratePageClasses(__DIR__ . "/classes", "RockCRM", "RockCRM");

    // now that all templates exist we can create some pages
    $root = $rm->createPage("RockCRM", "rockcrm", RootPage::tpl, 1, ['hidden', 'locked']);
    $rm->createPage("Accounting", "accounting", Accounting::tpl, $root, ['hidden', 'locked']);
    $rm->createPage("Invoices", "invoices", Invoices::tpl, $root, ['hidden', 'locked']);
  }
```

![image](https://user-images.githubusercontent.com/8488586/218277366-02548ff4-86c8-4d9f-8c1b-3726fc5dfce7.png)

Example of `Accounting.php`

```php
<?php

namespace RockCRM;

use ProcessWire\Page;
use RockMigrations\MagicPage;

class Accounting extends Page
{
  use MagicPage;

  const tpl = "rockcrm_accounting";
  const prefix = "rockcrm_accounting_";

  public function migrate()
  {
    $rm = $this->rockmigrations();
    $rm->migrate([
      'fields' => [],
      'templates' => [
        self::tpl => [
          'parentTemplates' => [
            RootPage::tpl,
          ],
        ],
      ],
    ]);
  }
}
```