# Testes de pagamento

Recomendamos que todos os testes sejam feitos somente em ambiente de sandbox e após os processos básicos de configuração e que sejam iniciados com o pagamento por boleto bancário.

Caso não tenha ainda uma conta de teste você deverá [criar conta de teste aqui](https://bem-vindo-sandbox.moip.com.br).

Para o processo de teste é necessário ter [autorizado o módulo](https://github.com/moip/magento2/wiki/Autorizando-o-M%C3%B3dulo) em Sandbox. Nossa Sandbox (ambiente de teste) segue o mesmo fluxo de autorização da produção, no entanto as credenciais de acessos são diferentes assim como a interface para acompanhamento dos testes.

Você poderá acompanhar seus pedidos de testes através do nosso painel de [conta sandbox](https://conta-sandbox.moip.com.br)


## Testando pagamento com boleto

Caso tudo ocorra tudo bem, na página de sucesso você poderá visualizar informações referentes ao seu boleto. Analise principalmente as informações recebidas na conta Moip para o endereço do cliente, caso necessário ajuste a parametrização de atributos que realizou no passo de configuração [Relacionamento de Atributos](https://github.com/moip/magento2/wiki/Relacionamento-de-Atributos) de nossa wiki


## Testando um pagamento aprovado com cartão de crédito

Você poderá realizar seu pedido com seu cartão de crédito pessoal, em sandbox não ocorre o processamento de pedido junto a operadora, ainda se preferir poderá usar os seguintes cartões para testes:


| Bandeira  	  | Número do cartão para Teste     	           | CVV  | Expiração |
| --------------- | ---------------------------------------------- | ---- | --------- |
| Visa       	  | 4747474747474747							   | 123  | 10/20	  |
| Mastercard 	  | 5453010000066167							   | 123  | 10/20	  |
| Elo       	  | 6362970000457013							   | 123  | 10/20	  |
| Dinners         | 36490102462661								   | 123  | 10/20	  |
| AmericanExpress | 376449047333005								   | 1234 | 10/20	  |
| Hiper       	  | 6370950000000005							   | 123  | 10/20	  |
| Hipercard       | 6062825624254001							   | 123  | 10/20	  |


## Testando um pagamento cancelado com cartão de crédito

Você pode seguir os mesmos passos de uma compra autorizada no entanto no campo "nome impresso" use o termo CANCELLED isto irá cancelar a transação como o motivo "indefinido".
 