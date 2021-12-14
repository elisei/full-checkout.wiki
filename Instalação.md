Antes de prosseguir com sua instalação recomendamos a verificação da [compatibilidade](wiki/Instalação#compatibilidades) de sua versão.

## Via composer
> :warning: **Atenção**: esse módulo tem versões específicas para Magento 2.3.x e 2.4.x

<details>
<summary>Magento 2.4.x</summary>
<p>

``` sh
composer require o2ti/full-checkout:101.1.*
```

</p>
</details>
<details>
<summary>Magento 2.3.x</summary>
<p>

``` sh
composer require o2ti/full-checkout:101.0.*
```

</p>
</details>

Após a instalação registre o módulo e faça a compilação 
``` sh
bin/magento setup:upgrade
bin/magento setup:di:compile
```
E se seu site estiver em produção faça o deploy de conteúdo
``` sh
bin/magento setup:static:deploy
```
## Instalação Manual (upload de arquivos)

> :warning: Esse módulo tem total dependência de outros módulo, por isso é recomendavel fazer a instalação via composer. No entanto se preferir você pode fazer a instalação dos demais módulos via composer ou até mesmo manual e então usar instalar esse módulo manualmente.

> :warning: **Atenção**: esse módulo tem versões específicas para Magento 2.3.x e 2.4.x

Faça o download do módulo
<details>
<summary>Download para versões Magento 2.4.x</summary>
<p>

[Clicando aqui](https://github.com/elisei/full-checkout/archive/refs/heads/Magento@2.4.zip)

</p>
</details>
<details>
<summary>Download para versões Magento 2.3.x</summary>
<p>

[Clicando aqui](https://github.com/elisei/full-checkout/archive/refs/heads/Magento@2.3.zip)


</p>
</details>

Em seu projeto:
- Acesse a pasta app
- Dentro dessa pasta crie ou acesse caso já tenha, a pasta code
- Dentro da pasta crie ou acesse a pasta O2TI
- Dentro da pasta O2TI crie a pasta FullCheckout
- Descompacte o conteúdo do zip recebido dentro dessa pasta

O caminho completo do módulo deverá ser:
app/code/O2TI/FullCheckout

<details>
<summary>Veja no vídeo exemplo desse passo a passo</summary>
<p>

https://user-images.githubusercontent.com/1786389/144749573-6264bb6b-6c63-49d1-8ff8-0da536818934.mp4

</p>
</details>


Após o upload dos arquivos, registre o módulo e faça a compilação:
``` sh
bin/magento setup:upgrade
bin/magento setup:di:compile
```

E se seu site estiver em produção faça o deploy de conteúdo
``` sh
bin/magento setup:static:deploy
```

## Temas não Less
Se o tema da loja não é baseado em less, comumente sem dependência do tema Luma/Blank você tem que instalar também o módulo ThemeNotLessFullCheckout

``` sh
composer require o2ti/theme-not-less-full-checkout
```

## Compatibilidades

### Magento 2.4.x - Tag's  100.1.*
Módulo testado nas versões 2.4.0 até 2.4.3-p1

### Magento 2.3.x - Tag's  100.0.*
Módulo testado nas versões 2.3.0 até 2.3.7-p2
