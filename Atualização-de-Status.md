# Atualização de Status
Toda a venda terá a comunicação de status final para a sua Magento, essa atualização de status é feita por:

- Webhook
- CronTab
- Manual

Vejas os detalhes de cada uma:

## Webhook
O Webhooks é o processo pelo qual a Moip atualizará o status do pedido em seu Magento.

### Como configurar
A configuração é automática, feita assim que autoriza o módulo.

> :warning: **Atenção**: A Moip limita a definição de até 5 preferência por conta. Caso tenha atingido esse limite entre em contato com o [suporte Moip](https://suporte.moip.com.br/hc/pt-br/categories/360003999833-Para-Vendedores-) ou [siga esse guia](https://github.com/wirecardBrasil/magento2/wiki/Removendo-Prefer%C3%AAncias-de-Webhooks-Cadastradas) e faça sozinho =)


### Não consigo receber a atualização
Caso tenha problemas com a notificação essas são as principais causas de erro no retorno de status:

1. Módulo desatualizado
2. SSL inválido, você pode verificar a validade de seu ssl aqui: https://www.sslshopper.com/ssl-checker.html
3. Domínio com acesso restrito. Acesso mediante senhas ou autenticações do tipo basic, configuração de dns locais...
4. Alterações no domínio após autorização do módulo (uso de https, virada de um domínio temporário para o domínio final)
5. Chave de acesso do Webhooks Inválida.
6. Bloqueio de firewall.

Para o caso 1, atualize usando o composer. 
Para os casos 2 e 3, não há o que possamos fazer requer ajuste do lado do servidor.
Para os casos 3 e 4, basta desconectar a autorização atual do módulo e refaze-la.
Para o caso 6, geralmente ocorre quando utiliza um serviço de CDN onde o firewall bloqueia nosso acesso, nesse caso você deverá incluir nosso atual range de ip na lista de autorizados, segue nossos ips:
* 208.74.31.190
* 179.184.92.12
* 209.134.53.120
* 209.134.48.178
* 208.74.31.108
* 54.165.108.234

## CronTab
O módulo irá consultar o status de cada pedido definido cujo o state é payment_review, esse processo depende da correta configuração do cron de sua loja.

Você pode ativar seu cron rodando na root de seu projeto:

```sh
bin/magento cron:install
```

## Manual

### Atualizar status através de consulta ao Moip
Acesse o pedido e clique em "Obter atualização de Pagamento"
![#1000156346 _ Pe](https://user-images.githubusercontent.com/1786389/124949309-d3df5380-dfe7-11eb-8b19-a38af94df3cc.png)

### Decisão do gestor do site
> :warning: **Atenção**: A tomada de decisão pelo gestor não altera o real status pedido junto ao Moip.

O gestor do site pode tomar a decisão independente do real status do pedido no Moip. Para isso acesse o pedido e realize a ação desejada:
![#1000156346 _ Pe (1)](https://user-images.githubusercontent.com/1786389/124949576-10ab4a80-dfe8-11eb-833e-6653d6084a75.png)