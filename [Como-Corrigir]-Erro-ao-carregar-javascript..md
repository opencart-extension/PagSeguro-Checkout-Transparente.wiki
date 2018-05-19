Olá,

Segue um tutorial básico para corrigir o erro supracitado.

O problema é que a loja não está carregando os script. Para corrigir basta alterar o arquivo **catalog/view/theme/\*/template/common/header.(tpl|twig)** para que esses arquivos possam ser carregados.

**Script Modo Produção**
```html
<script type="text/javascript" src="https://stc.pagseguro.uol.com.br/pagseguro/api/v2/checkout/pagseguro.directpayment.js"></script>
```

**Script Modo Teste**
```html
<script type="text/javascript" src="https://stc.sandbox.pagseguro.uol.com.br/pagseguro/api/v2/checkout/pagseguro.directpayment.js"></script>
```

Observações:
 - O código acima **DEVE** ser adicionado antes da tag **<\/head>**
 - Utilize **apenas** uma opção

Após as alterações acesse `Admin` > `Extension` > `Modification` > `Refresh`