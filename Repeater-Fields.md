RockMigrations has first class support for repeater fields:

```php
$rm->createField("my_repeater", "repeater", [
  'label' => 'Test',
  'fields' => [
    'title' => ['label' => 'foo'],
  ],
]);
```

Note that ProcessWire's export/import features use `repeaterFields` and `fieldContexts` array keys instead of RockMigration's `field` syntax.

This change was introduced in RockMigrations v2.9.0 - before that version the old syntax was like this:

```php
// outdated syntax!!
$rm->createField("my_repeater", "repeater", [
  'label' => 'Test',
  'repeaterFields' => [
    'title',
  ],
  'fieldContexts' => [
    'title' => ['label' => 'foo'],
  ],
]);
```