# Atualização de Status
Toda a venda terá a comunicação de status final a seu Magento, essa atualização de status é feita por:

- Webhook
- CronTab

Vejas os detalhes de cada uma:

## Webhook
A preferência de Webhooks é definida automaticamente quando autoriza o app, não requer nenhuma ação manual.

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

  