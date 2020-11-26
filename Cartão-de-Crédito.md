# Cartão de crédito
Configure o comportamento do método cartão de crédito em seu Magento.

## Captura de dados no formulário de pagamento
Você pode optar por capturar informações relevantes para a comunicação usando o formulário de pagamento para reescrever as informações que nos são enviadas via API, para isso altere conforme desejar as opções do que capturar no formulário:

![Cc-Captura-de-Dados](https://user-images.githubusercontent.com/1786389/100378284-934f3e80-2ff1-11eb-9a8e-e00051f9ef6a.png)

## Parcelamento
Essa definição das regras de parcelamento são feitas em:
![Cc-Parcelamento](https://user-images.githubusercontent.com/1786389/100378580-25574700-2ff2-11eb-9b7c-ed60466c950e.png)

Você pode personalizar as configurações de juros que sua loja irá praticar. Essa personalização não afetará as taxas que o Moip irá comprar em sua conta, no entanto você pode optar por assumir parte dos juros ou até mesmo assumir todo o juros de parcelamento para cada parcela.

O primeiro passo é entender o modelo de juros que é praticado, se é um juros composto ou juros simples, aqui você poderá consultar seu gerente de conta Moip, geralmente as cobranças de juros nas contas Moip são de juros simples.

### Número máximo de parcelas

![Número Máximo](http://loja.moip.com.br/magento2/tutorial/parcelas_numero_maximo.png)

No Moip o máximo de parcelamento possível é de 12 vezes. Mas você pode escolher reduzir número de parcelas de acordo com sua regra de negócio.

### Valor mínimo por parcela

![Valor Mínimo](http://loja.moip.com.br/magento2/tutorial/parcelas-valor-minimo.png)

No Moip o valor mínimo por parcela não pode ser inferior a 5 reais, mas caso queira pode alterar esse valor para a sua regra de négocio exemplo valor mínimo de parcela de 20 reais.

### Taxa de juros para cada parcela

![Taxa de Juros](http://loja.moip.com.br/magento2/tutorial/parcelas-taxas-de-juros.png)

Na primeira instalação iremos aplicar os valores padrões de nosso módulo você poderá alterar esses valores de acordo com seu contrato individual conosco ou mesmo adequar a sua regra de negócio. 

### Exemplo de regra de negócio

Sua loja parcela os pedidos em 4x sem juros com o valor mínimo de 20 reais por parcela.
Nesse caso altere o "Valor mínimo da parcela" para 20

![Valor Mínimo Personalizado](http://loja.moip.com.br/magento2/tutorial/parcelas-valor-minimo-custom.png)

e a taxa de juros aplicada nas parcelas 2, 3 e 4 para 0. 

![4x sem juros](http://loja.moip.com.br/magento2/tutorial/parecelas-sem-juros.png)
