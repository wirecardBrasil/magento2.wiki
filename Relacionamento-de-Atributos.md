# Relacionamento de atributos

Você pode personalizar via admin o relacionamento de campos entre a sua aplicação e a nossa API, por padrão os valores esperados são setados na instalação do módulo como:

| Moip | Magento | Validação Requerida | Tipo de dados esperado
| ------ | ------ | ------ | ------ |
| Nome | firstname + lastname | Obrigatório | String
| Email | email | Obrigatório | email
| CPF/CNPJ | vat_id | Obrigatório e validado | Int
| Telefone | telephone | Obrigatório e validado | Int
| CEP | zipcode | Obrigatório e validado | Int
| Logradouro | street_1 | Obrigatório | string
| Número | street_2 | Obrigatório | int
| Bairro | street_3 | Obrigatório | string
| Complemento | street_4 | Opcional | string

No seu admin você pode alterar esse relacionamento de atributos, para isto vá em Lojas -> Configurações -> Métodos de pagamento -> Moip Base Abra a sessão Configuração Avançada e altere o relacionamento.

![img](http://loja.moip.com.br/magento2/tutorial/configuracao_atributo.png)

Nesse processo você poderá definir de onde obtem os atributos de cpf, cnpj, nome da empresa, podendo estes serem obtidos do formulário de criação de conta (customer) ou do formulário de checkout (address, tanto shipping como o billing).

Esse processo permite apenas alterar o relacionamento e não a validação que esperamos receber dos atributos.

