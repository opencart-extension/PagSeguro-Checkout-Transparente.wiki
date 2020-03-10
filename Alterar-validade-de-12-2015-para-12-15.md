1. Abra o arquivo [*catalog/view/theme/default/template/extension/payment/pagseguro_cartao.twig*](https://github.com/opencart-extension/PagSeguro-Checkout-Transparente/blob/master/upload/catalog/view/theme/default/template/extension/payment/pagseguro_cartao.twig#L36) e, na linha 36, substitua por

```html
<input class="form-control" type="text" id="validade" name="validade" placeholder="Ex: 12/20" size="5" />
```

2. No mesmo arquivo, no entanto, na [linha 234](https://github.com/opencart-extension/PagSeguro-Checkout-Transparente/blob/master/upload/catalog/view/theme/default/template/extension/payment/pagseguro_cartao.twig#L234), substitua o código por

```js
expirationYear: "20" + expiration[1],
```

3. Feito isso, basta salvar as alterações e testar.