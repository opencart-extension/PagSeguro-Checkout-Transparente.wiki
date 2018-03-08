O problema é que a loja não está carregando os script. Para corrigir basta alterar o arquivo 

**catalog/view/theme/*/template/header.tpl** para que esses arquivos possam ser carregados.

**Script Modo Produção**

    <script src="https://stc.pagseguro.uol.com.br/pagseguro/api/v2/checkout/pagseguro.directpayment.js"></script>

**Script Modo Teste**

    <script src="https://stc.sandbox.pagseguro.uol.com.br/pagseguro/api/v2/checkout/pagseguro.directpayment.js"></script>