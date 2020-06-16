Não recomendamos a instalação manualmente ela deve ser feita via composer.

Na raiz do site execute:
``` sh
composer require o2ti/full-checkout
```

Após a instalação habilite o módulo

``` sh
php bin/magento module:enable O2TI_FullCheckout
bin/magento setup:upgrade --keep-generated 
```