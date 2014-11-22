Via composer

Crie o composer.json 

// composer.json

```{

    "name": "marabesi/gnre",

    "description": "API para a emissão de guias GNRE para a SEFAZ",

    "license": "GNU",

    "authors": [

        {

            "name": "Matheus Marabesi",

            "email": "matheus.marabesi@gmail.com"

        }

    ],

    "minimum-stability": "beta",

    "require": {

        "php": ">=5.3.0",

        "mikey179/vfsStream": "1.*",

        "dompdf/dompdf" : "0.6.*"

    },

    "autoload": {

        "psr-0": {

            "Gnre": "lib"

        }
```

execute o composer.phar install

ATENÇÃO!!!

O dompdf foi incluído a pouco tempo no github e no composer e por este motivo existem alguns bug

Após a instalação vá até o arquivo.

gnrephp/vendor/dompdf/dompdf/dompdf_config.custom.inc.php

Inclua a linha 

define("DOMPDF_ENABLE_AUTOLOAD", false);

Salve o arquivo e execute o composer novamente.

execute o composer.phar update
