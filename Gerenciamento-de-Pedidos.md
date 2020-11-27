# Gerenciamento de pedidos

No painel administrativo da loja, o gestor terá a opção de Autorizar, Cancelar e Reembolsar seus pagamentos, no entanto essa funções **não tem relação direta com a venda na Wirecard**, elas estão presentes apenas para facilitar uma ação manual sobre pedidos. 

O update de status que tem relacionamento direto com a na Wirecard é feito diretamente por Webhook ou CronTab.

# Autorizar pagamento

No cenário de autorização da venda pela Wirecard é feita a comunicação via Webhooks.

Caso queira tomar a decisão independe do status final na Wirecard, no painel administrativo ao acessar o pedido basta clicar no botão "Autorizar pagamento", **lembrando que essa ação não afetará o status da venda na Wirecard**.

# Cancelar pagamento

No cenário de cancelamento da venda pela Wirecard é feita a comunicação via Webhooks.

Caso queira tomar a decisão independe do status final na Wirecard, no painel administrativo ao acessar o pedido basta clicar no botão "Negar Pagamento", **lembrando que essa ação não afetará o status da venda na Wirecard**.

# Reembolso do pagamento

No cenário de reembolso da venda pela Wirecard é feita a comunicação via Webhooks. Mesmo sendo um reembolso parcial no Magento ele será recebido como reembolso total.

Caso queira tomar a decisão independe do status final na Wirecard, no painel administrativo ao acessar a fatura basta clicar no botão "Reembolsar", **lembrando que essa ação não afetará o status da venda na Wirecard**. Essa ação é recomendada caso queira realizar apenas um reembolso parcial, realizando primeiro em seu Magento e depois em sua conta Wirecard.