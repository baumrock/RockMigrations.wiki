Working with multiple instances of one ProcessWire site means that you might need (or want) to use different configurations for different instances. For example you could want to have `$config->debug = true` for your local development and staging system, but have `$config->debug = false` for the production environment.

On the other hand, you might want to share several config settings across all instances.

The solution that I'm using for years now is that I create two config files:

- `/site/config.php`: Takes all settings that are common across all instances
- `/site/config-local.php`: Takes all instance-specific settings

# config.php

This file CAN be part of your git repository if you don't store any sensitive data in it!

```php
<?php

namespace ProcessWire;

if (!defined("PROCESSWIRE")) die();

/** @var Config $config */

/*** SITE CONFIG *************************************************************************/
$config->useFunctionsAPI = false;
$config->usePageClasses = true;
$config->useMarkupRegions = false;
$config->prependTemplateFile = '_init.php';
$config->appendTemplateFile = '_main.php';
$config->templateCompile = false;

/*** INSTALLER CONFIG ********************************************************************/
$config->dbPort = '3306';
$config->dbCharset = 'utf8mb4';
$config->dbEngine = 'InnoDB';

$config->chmodDir = '0755'; // permission for directories created by ProcessWire
$config->chmodFile = '0644'; // permission for files created by ProcessWire

$config->timezone = 'Europe/Vienna';
$config->defaultAdminTheme = 'AdminThemeUikit';
$config->installed = 1675696905;

$config->debug = false;

$localConfig = __DIR__ . "/config-local.php";
if (is_file($localConfig)) include $localConfig;
```

# config-local.php

The local config should never be part of your git repo!

### DDEV Example

```php
<?php

namespace ProcessWire;

/** @var Config $config */
$config->debug = true;
$config->advanced = true;
$config->dbName = 'db';
$config->dbUser = 'db';
$config->dbPass = 'db';
$config->dbHost = 'db';
$config->userAuthSalt = '1234';
$config->tableSalt = '1234';
$config->httpHosts = ['yourproject.ddev.site'];

// this will prevent logouts when using devtools mobile switch
$config->sessionFingerprint = false;

// RockFrontend
$config->livereload = 1;

// RockMigrations
// $config->filesOnDemand = 'https://your-live.site/';
$config->rockmigrations = [
  'syncSnippets' => true,
];

// TracyDebugger
$config->tracy = [
  'outputMode' => 'development',
  'guestForceDevelopmentLocal' => true,
  'forceIsLocal' => true,
  'localRootPath' => '/local/path/to/project/',
  'numLogEntries' => 100, // for RockMigrations
];
```

### Staging Example

```php
<?php

namespace ProcessWire;

/** @var Config $config */
$config->debug = true;
$config->advanced = true;
$config->dbName = 'your_db';
$config->dbUser = 'your_db_user';
$config->dbPass = '1234';
$config->dbHost = 'localhost';
$config->userAuthSalt = '1234567';
$config->tableSalt = '1234567';
$config->httpHosts = ['yourproject.staging.yourdomain.com'];

// TracyDebugger
$config->tracy = [
  'localRootPath' => '/local/path/to/project/',
  'numLogEntries' => 100, // for RockMigrations
];
```
