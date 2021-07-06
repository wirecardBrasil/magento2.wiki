# Gerenciamento de pedidos

No painel administrativo da loja, o gestor terá a opção de Autorizar, Cancelar e Reembolsar seus pagamentos, no entanto essa funções **não tem relação direta com a venda na Moip**, elas estão presentes apenas para facilitar uma ação manual sobre pedidos. 

O update de status que tem relacionamento direto com a na Moip é feito diretamente por Webhook ou CronTab.

# Aceitar pagamento

No cenário de autorização da venda pela Moip é feita a comunicação via Webhooks.
> :warning: **Atenção**: Dentro do pedido em sua Magento você pode utilizar o botão **Obter atualização do pagamento** para obter o último status para esse pedido.

Caso queira tomar a decisão independe do status final na Moip, no painel administrativo ao acessar o pedido basta clicar no botão "Autorizar pagamento", **lembrando que essa ação não afetará o status da venda na Moip**.

# Negar pagamento

No cenário de cancelamento da venda pela Moip é feita a comunicação via Webhooks.
> :warning: **Atenção**: Dentro do pedido em sua Magento você pode utilizar o botão **Obter atualização do pagamento** para obter o último status para esse pedido.

Caso queira tomar a decisão independe do status final na Moip, no painel administrativo ao acessar o pedido basta clicar no botão "Negar Pagamento", **lembrando que essa ação não afetará o status da venda na Moip**.

# Reembolso do pagamento
> :warning: **Atenção**: Todos os reembolsos devem ser efetuados diretamente em sua **Magento**

Em seu painel Magento, acesse o pedido, dentro dele acesse a fatura e clique em "Memorando de Crédito".

Caso seja um pedido por boleto você precisará informar os dados da conta bancaria do cliente para o reembolso.

Você ainda pode definir o que será reembolsado: o valor total, ou apenas alguns itens do pedido, o frete...

Ao clicar em "Reembolso" a Magento irá comunicar a ação ao Moip, o seu cliente precisará apenas aguarda a conclusão do reembolso, em caso de uma compra com cartão de crédito pode levar até 2 ciclos de fatura para ser apresentado, no caso de um reembolso por conta corrente o período de até 4 dias úteis.