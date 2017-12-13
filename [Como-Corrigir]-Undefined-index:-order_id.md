Se possível siga esses passos:

1. Abra o arquivo https://github.com/opencart-extension/PagSeguro-Checkout-Transparente/blob/master/upload/catalog/controller/extension/payment/pagseguro_boleto.php#L179

2. Na linha em destaque adicione o seguinte código:
```php
$result["order_id"] = $order_id;
```

3. Substitua o código https://github.com/opencart-extension/PagSeguro-Checkout-Transparente/blob/master/upload/catalog/view/theme/default/template/extension/payment/pagseguro_boleto.twig#L66 por
```js
data: 'status=' + json.status + "&order_id=" + json.order_id,
```

4. Substitua o código https://github.com/opencart-extension/PagSeguro-Checkout-Transparente/blob/master/upload/catalog/controller/extension/payment/pagseguro_boleto.php#L179 por
```php
$this->model_checkout_order->addOrderHistory($this->request->post['order_id'], $status);
```

5. É necessário fazer nos arquivos **pagseguro_cartao.php** e **pagseguro_debito.php** que se encontram na mesma pasta que **pageguro_boleto.php**