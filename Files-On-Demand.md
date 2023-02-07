When working with RockMigrations you will likely have multiple instances of the same site (eg local development via *DDEV* and remote *staging* and *production* system).

Keeping all instances in sync manually is a tedious task, so RockMigrations comes with a helper:

```php
$config->filesOnDemand = 'https://yoursite.com/';
```

If you add that line to your PW config-local.php file (see [docs](Setting-up-different-config.php-files)) then RockMigrations will try to download all assets that are requested from the PW API. The technique comes from Ryan and was described [here](https://processwire.com/blog/posts/pw-3.0.137/#on-demand-mirroring-of-remote-web-server-files-to-your-dev-environment)).

The feature will work both for the frontend (eg showing an image gallery) and the backend of your site (eg when editing the page where you can upload and manage files in an image field).

## Caution

If you open a page that requests many large assets it can take some time to download those assets and your site can seem to be unresponsive where it is actually just downloading in the background! On all following page requests the assets will be available and the page load will be as fast as always.

Another problem can be that if you have an outdated version of the database on your local development environment, RockMigrations will try to download files that do not any more exist on the remote. In that case every request will be slow, because RM will try to download that file again and again.

To solve that problem just download a fresh copy of the database so that RM will only try to access files that really exist on the remote.