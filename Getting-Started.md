`<?php
require_once('../vendor/autoload.php');

\Ascension\Core::__loadSettings();

\Ascension\Core::addDataStorageObject("8x8",
    new \DBExample\DatabaseConnector\MSSQLConnector(
        \Ascension\Core::$Resources['Settings']->Database->Hostname,
        \Ascension\Core::$Resources['Settings']->Database->Database,
        \Ascension\Core::$Resources['Settings']->Database->UID,
        \Ascension\Core::$Resources['Settings']->Database->PWD
    )
);

\Ascension\Core::ascend();`
