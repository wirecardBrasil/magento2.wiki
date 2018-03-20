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

## Dicas úteis

### Captura do CPF
Há 2 possibilidades de uso de campos nativo para gravar o CPF do cliente são elas:

- O atributo relacionado a address:
Você pode utilizar o vat_id para receber o campo CPF, nesse caso o atributo é de endereço e torna possível usar o checkout anonimo bem como outras ferramentas para otimizar a experiência do usuário.

![img](https://lh5.googleusercontent.com/mS9uevTdxojG-Z4bPgffhiyJWqkH7N5b0r8Y_KmKGMQFFx48upGq2JHu9zc0yOLp1CohuUZyRMZVK4SlB_Ta=w1366-h648-rw)

- O atributo relacionado ao customer:
O taxvat habilitado em
![img](https://lh3.googleusercontent.com/ddiYlp-fDia4OBF35eHwPwAbUnG-DQb_Qclo1MN55usQfGMmXnHi82tfqkUoxJqa8wizmflW5TFIucLdC70M=w1366-h648-rw)
a desvantagem desse modelo é que ele impede o uso do checkout anonimo, tornando obrigatório o cliente já ter uma conta para finalizar um pedido. Além é claro de limitar uso de ferramentas como social login. E para desativar checkout anonimo altere as configurações de finalização de pedido:
![img](https://lh3.googleusercontent.com/S-GBpvNxC79vb7dJUc_GFmp3gMLFFVDzWqfZTGaocVY8XIrt3B0oslIOMMVW8GDAzLFKonmH7XFbRN-ZRtGk=w1366-h648-rw)

Mas é claro que você pode criar sua própria regra de negócio e determinar a sessão de relacionamento de atributos do nosso módulo aonde será obtido o CPF de seu processo cadastral. Essa são apenas dicas que utilizam os processos nativo do Magento para captura da informação.

### Endereço
Após a instalação do Magento os valores pré-definidos do endereço são de 2 linhas, nossa sugestão é para que altere para 4 linhas, esse processo pode ser feito em:
![img](https://lh3.googleusercontent.com/LCl-kCC-jYhLhIh_PvCBT03WmkKsDtNnEHA7E5-BVBAP8ojIzq3qFYrr9cStbancScooxYkzSYmZT8pYaPU0=w1366-h648-rw)

E termine em nosso módulo a seguinte configuração:
1ª Posição do array de endereço receberá o logradouro
2ª Posição do array de endereço receberá o número
3ª Posição do array de endereço receberá o bairro
4ª Posição do array de endereço receberá o complemento

Note que no magento 2 quando a posição de um array não for preenchida, ao contrario do magento 1, ela não é "preservada" ficando o item subsequente como a posição do item não preenchido, exemplo se colocar o completo como posição 3 e não preencher ao preencher a posição 4 como um bairro o Magento irá gravar no index 3 o valor do campo 4, por isto a recomendação.


