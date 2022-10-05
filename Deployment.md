# Add Translations to GIT

In this example we will use the german language pack for our default language. We want to add all translations to GIT so that we can upload new translations on local DEV and then simply push to staging/production.

## Create Translations

You can either do that manually or by using RockMigrations:

```php
// install german language pack for the default language
// this will install language support, download the ZIP and install it
$rm->setLanguageTranslations('DE');
```

In our example that created the language with id `1025` (we will use this id for all following examples.

Then make sure that the content of this folder is added to your GIT repo:

```
# .gitignore
# exclude all files
/site/assets/files/*
# dont ignore files of given page (eg language files)
!/site/assets/files/1025
```

Then add those files to your repo and commit - this should look something like this:

<img src=https://i.imgur.com/irQLI4S.png height=300>

Now we just need to push this folder to the shared folder on deployment:

```php
// /site/deploy.php
// push german translations to staging/production
$deploy->push('/site/assets/files/1025');
```