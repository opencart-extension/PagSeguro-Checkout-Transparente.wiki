Se você recebeu uma mensagem como essa (ver abaixo), então siga o passo a passo.

 > Para garantir a segurança das suas transações, o PagSeguro está atualizando os protocolos de segurança.
 > 
 > A partir de 30/06/2018 o protocolo TLS (Transport Layer Security) será atualizado, apenas aceitando a versão 1.2.
 > 
 > É muito importante que você verifique se seu sistema está pronto para atualizar o TLS 1.2.

**Tutorial:**
1. Acesse o arquivo `catalog/model/extension/payment/pagseguro.php`
2. Procure os trechos `curl_setopt($ch, CURLOPT_URL, $url);`
3. Caso tenha encontrado o trecho supracitado, basta adicionar, na linha posterior, o código `curl_setopt($ch, CURLOPT_SSLVERSION, CURL_SSLVERSION_TLSv1_2);`

**Exemplo de como deve ficar:**

    $ch = curl_init();
    curl_setopt($ch, CURLOPT_URL, $url);
    curl_setopt($ch, CURLOPT_SSLVERSION, CURL_SSLVERSION_TLSv1_2);