# Webhooks 

A preferência de Webhooks é definida automaticamente quando autoriza o app, não requer ação manual.

Caso tenha problemas com a notificação essas são as principais causas de erro no retorno de status:

1. Módulo desatualizado
2. SSL inválido, você pode verificar a validade de seu ssl aqui: https://www.sslshopper.com/ssl-checker.html
3. Domínio com acesso restrito. Acesso mediante senhas ou autenticações do tipo basic, configuração de dns locais...
4. Alterações no domínio após autorização do módulo (uso de https, virada de um domínio temporário para o domínio final)
5. Chave de acesso do Webhooks Inválida.

Para o caso 1, atualize usando o composer. 
Para os casos 2 e 3, não há o que possamos fazer requer ajuste do lado do servidor.
Para os casos 3 e 4, basta desconectar a autorização atual do módulo e refaze-la.