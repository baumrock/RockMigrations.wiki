# Magic Page Classes

Note that all below only works if the template of the pageclass does already exist! See [here how to use the `migratePageClasses` method](https://github.com/baumrock/RockMigrations/wiki/Ship-your-Module-with-Custom-Page-Classes).

## Introduction

If you are not using [custom page classes](https://processwire.com/blog/posts/pw-3.0.152/#new-ability-to-specify-custom-page-classes) yet I highly recommend to start using them now! Without them every page is a "stupid" page object, but when using custom page classes you add so much more logic to your code and suddenly every event is an EventPage and every newsitem is a NewsPage. You avoid hook-hell and your IDE can assist you because it suddenly understands your code!

The problem with custom page classes is, that they do not trigger `init()` and `ready()` automatically. That means you can't attach hooks in custom page classes by default. But hooks that belong to the page class should in my opinion be written in the pageclass file and not in /site/ready.php! When using RockMigrations you can make your pageclass even smarter and attach hooks directly from within it's own pageclass file:

```php
// example pageclass
<?php namespace ProcessWire;
class DemoPage extends Page {
  use RockMigrations\MagicPage;
}
```

That's all you need to do!

## Attaching Hooks

Now you can attach hooks in init() and ready():

```php
// example pageclass
<?php namespace ProcessWire;
class DemoPage extends Page {
  use RockMigrations\MagicPage;

  public function init() {
    // attach hooks here
    $this->wire->addHookAfter(...);
  }

  public function ready() {
    // or here
    $page = $this->wire->page; // currently viewed page
    $this->wire->addHookAfter(...);
  }

}
```

## Magic Methods

A `MagicPage` does also have other magic methods that make the most common hooks a lot easier to use:

- editForm($form) instead of hooking ProcessPageEdit::buildForm
- onSaveReady() instead of hooking Pages::saveReady

For all available methods see `MagicPages::addMagicMethods()`!

Note that this feature loads one page of each available template at every boot so it has a little performance penalty. If you have many templates you can disable the feature by setting `$config->useMagicClasses = false`.

## Magic Assets

If your page is a MagicPage it will load YourPage.css and YourPage.js files automatically in the PW backend when editing any page of type YourPage.

Example:

```php
// /site/classes/HomePage.php

// /site/classes/HomePage.css
div { outline: 2px solid red; }

// /site/classes/HomePage.js
alert('You are editing the HomePage');
```