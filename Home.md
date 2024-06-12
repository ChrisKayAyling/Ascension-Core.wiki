# Ascension Core - A lightweight PSR4 Routing and templating system.

### How to use

To bring in Ascension Core into your project the following code can be added to your composer.json. 

```
{
    "name": "yourexample/project",
    "description": "An Example applicaiton",
    "require": {
        "ascension/core": "1.*.*"
    },
    "repositories": [
        {
            "type": "git",
            "url": "https://github.com/ChrisKayAyling/Ascension-Core"
        }
    ],
    "authors": [
        {
            "name": "An Example User",
            "email": "user@example.com"
        }
    ],
    "autoload": {
        "psr-0" : {"": "lib"}
    }
}
```

### Bootstrapping the core

```
<?php

use Ascension\Core;

require_once('../vendor/autoload.php');

Core::$Debug = false;
Core::$TemplateDevelopmentMode = true;

try {
    session_start();
    /* Load Core settings */
    Core::__loadSettings();
    /* End load core settings */

    /* Add Custom Templating Objects */
    Core::addCustomTemplate('Header', 'components/header.twig');
    Core::addCustomTemplate('Navigation', 'components/navigation.twig');
    Core::addCustomTemplate('Footer', 'components/footer.twig');
    /* End Custom Templating */

    /* Support Cli based routing */
    if (isset($argv[1]) && isset($argv[2])) {
        Core::$Route['controller'] = $argv[1];
        Core::$Route['method'] = $argv[2];
    } else {
        Core::$Route['controller'] = "Home";
        Core::$Route['method'] = "main";
    }
    /* End of support for Cli based routing

    /* Add data storage objects here */
    Core::addDataStorageObjects();
    /* End of addDataStorageObjects */

    Core::ascend();


} catch (Exception $e) {
    new Ascension\ExceptionPrinter($e->getMessage());
}


```

### Core Properties

```Core::$Debug = false;``` - Shows the Kint PHP debugger for Core routing and functionality - NB: Must be disabled for XHR related calls to take place.

```Core::$TemplateDevelopmentMode = true;``` - Enables the rapid re-caching of Twig templates, especially useful in a development environment, for production this can be turned off for faster Twig rendering.

```Core::$EnableCommonHelpers = true;``` - Enables or disables the Common property set within the XHR calls made to the system. This property contains helper data such as time and date as well as well as the contents of _SESSION.

```Core::addCustomTemplate('Header', 'components/header.twig');``` - addCustomTemplate specifies a custom template that will used to override the pre packaged templates contained within the core directory.



