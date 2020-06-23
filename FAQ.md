# Principais dúvidas e respostas

## Capturar o documento fiscal (CPF ou CNPJ)

O processo de configuração é feito conforme [descrito aqui](https://github.com/elisei/full-checkout/wiki/Configura%C3%A7%C3%B5es#captura-de-documento-fiscal).

## Padrão de endereço

O padrão adotado pelo checkout é de 4 linhas sendo elas capturadas em:

| Valor esperado | Posição | Validação Requerida
| ------ | ------ | ------ 
| Logradouro (rua) | street_1 | Obrigatório 
| Número | street_2 | Obrigatório 
| Bairro | street_3 | Obrigatório 
| Complemento | street_4 | Opcional 

No checkout o consumidor irá ver os campos de endereço como rua, número, complemento e bairro, a alteração de posição das linhas de street é para facilitar a visualização dos dados, realizando um tratamento para a posição possivelmente nula do valor de endereço complemento.

## A busca de endereço não funciona

Verifique se possuí outros módulo que atue sobre o postcode


## Como personalizar o layout

Em seu tema crie as pastas O2TI_FullCheckout/web/css/source e copie e edite o arquivo [_module.less](../blob/master/view/frontend/web/css/source/_module.less)