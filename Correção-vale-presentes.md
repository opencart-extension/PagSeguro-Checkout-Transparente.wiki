Caso o valor total seja duplicado, faça o seguinte:

1) Abra os arquivos:

 - [catalog/controller/extension/payment/pagseguro_boleto.php](https://github.com/opencart-extension/PagSeguro-Checkout-Transparente/blob/master/upload/catalog/controller/extension/payment/pagseguro_boleto.php#L91)
 - [catalog/controller/extension/payment/pagseguro_cartao.php](https://github.com/opencart-extension/PagSeguro-Checkout-Transparente/blob/master/upload/catalog/controller/extension/payment/pagseguro_cartao.php#L124)
 - [catalog/controller/extension/payment/pagseguro_debito.php](https://github.com/opencart-extension/PagSeguro-Checkout-Transparente/blob/master/upload/catalog/controller/extension/payment/pagseguro_debito.php#L92)

2) Substitua a linha destacada (ver *links* acima) pelo código abaixo:

```php
$total = 0;
$totals = [
    "total" => &$total
];
$this->load->model('extension/total/sub_total');
$this->model_extension_total_sub_total->getTotal($totals);

/* Valores extra (Desconto e Acréscimo) */
$data["extraAmount"] = $order_info["total"] - $total;
```