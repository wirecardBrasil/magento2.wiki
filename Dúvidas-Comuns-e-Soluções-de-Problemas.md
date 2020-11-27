# Dúvidas comuns

<details>
<summary><i>Como instalar?</i></summary>

Temos 3 métodos disponíveis:

*  [Via Composer](https://github.com/wirecardBrasil/magento2/wiki/Instala%C3%A7%C3%A3o#instala%C3%A7%C3%A3o-via-composer)
*  [Via Magento Marketplace](https://github.com/wirecardBrasil/magento2/wiki/Instala%C3%A7%C3%A3o#instala%C3%A7%C3%A3o-via-magento-marketplace)
*  [Manual](https://github.com/wirecardBrasil/magento2/wiki/Instala%C3%A7%C3%A3o#manual)

</details>

<details>
<summary><i>Como gerenciar meus pedidos?</i></summary>

Toda a comunicação de status da sua venda é feita e**xclusivamente pela Wirecard**, retornando a venda como paga, cancelada ou reembolsada.

No entanto caso queira realizar manualmente as ações consulte a documentação:

* [Autorizar pagamento](https://github.com/wirecardBrasil/magento2/wiki/Gerenciamento-de-Pedidos#autorizar-pagamento)
* [Negar pagamento](https://github.com/wirecardBrasil/magento2/wiki/Gerenciamento-de-Pedidos#negar-pagamento)
* [Reembolso](https://github.com/wirecardBrasil/magento2/wiki/Gerenciamento-de-Pedidos#reembolso-do-pagamento)

</details>


<details>
<summary><i>Como obter suporte?</i></summary>

Você abrir um [reporte de erro aqui](https://github.com/wirecardBrasil/magento2/issues/new) pelo GitHub relatando o problema que possuí.

Ou ainda entrar em contato por email em magento@moip.com.br

</details>

<details>
<summary><i>Como capturar o CPF/CNPJ?</i></summary>

Você precisa primeiro definir o tipo de finalização que deseja. Há 2 processos distintos:

- O cliente irá passar as informações diretamente em meu **checkout**

Para esse cenário siga essa [orientação](https://github.com/wirecardBrasil/magento2/wiki/Relacionamento-de-Atributos#cpfcnjp-no-checkout) detalhada.

- O cliente precisa primeiro se **cadastrar** no site para então realizar um pedido

Para esse cenário siga essa [orientação](https://github.com/wirecardBrasil/magento2/wiki/Relacionamento-de-Atributos#cpfcnjp-no-cadastro) detalhada.

</details>


<details>
<summary><i>Eu posso fazer split com esse módulo?</i></summary>

Por padrão esse módulo não oferece split ou ações de voltadas para marketplace, no entanto esse módulo de código aberto e seu desenvolvedor pode estender algumas funcionalidades para implementação dessa regra de negócio.

</details>


<details>
<summary><i>Onde insiro o token e key?</i></summary>

Esse módulo trabalha com login oAuth 2.0 não sendo necessário o uso de token e key. Para mais informações de como configurar sua conta veja esse tópico de nossa [Wiki](https://github.com/wirecardBrasil/magento2/wiki/Autorizando-o-M%C3%B3dulo)

</details>

<details>
<summary><i>Como funciona a atualização de status?</i></summary>

Nosso módulo oferece atualização por webhook e tem como contigência um serviço de cron para acompanhamento de status de seu pedido. Para mais informações consulte a sessão Atualização de [status](https://github.com/wirecardBrasil/magento2/wiki/Atualiza%C3%A7%C3%A3o-de-Status)

</details>

<details>
<summary><i>Qual o status inicial do pedido de meu cliente?</i></summary>

Independente da forma escolhida seu pedido será recebido com o state 'payment_review' e status 'payment_review'

</details>


<details>
<summary><i>Qual o status final do pedido de meu cliente?</i></summary>

Quando tivermos um retorno de pago iremos comunicar o seu site sobre o pagamento, gerando uma invoice associada ao pedido, ficando por tanto como state 'processing' e status 'processing'

</details>

<details>
<summary><i>Quais as bandeiras aceitas no método cartão de crédito?</i></summary>

São 7 as bandeiras aceitas:

- ![Visa](https://raw.githubusercontent.com/wirecardBrasil/magento2/master/view/base/web/images/cc/vi.svg) 
- ![MasterCard](https://raw.githubusercontent.com/wirecardBrasil/magento2/master/view/base/web/images/cc/mc.svg)
- ![Elo](https://raw.githubusercontent.com/wirecardBrasil/magento2/master/view/base/web/images/cc/elo.svg)
- ![AmericanExpress](https://raw.githubusercontent.com/wirecardBrasil/magento2/master/view/base/web/images/cc/ae.svg)
- ![DinersClub](https://raw.githubusercontent.com/wirecardBrasil/magento2/master/view/base/web/images/cc/dn.svg)
- ![Hiper](https://raw.githubusercontent.com/wirecardBrasil/magento2/master/view/base/web/images/cc/hi.svg)
- ![Hipercard](https://raw.githubusercontent.com/wirecardBrasil/magento2/master/view/base/web/images/cc/hc.svg)

</details>


<details>
<summary><i>Qual o tempo para um boleto ser definido como cancelado?</i></summary>

Após a data de vencimento, que você configura em sua loja, são até 5 dias corridos para que o banco comunique o não pagamento a Wirecard que então comunica ao seu site.

</details>


<details>
<summary><i>Qual o tempo para um boleto ser definido como pago?</i></summary>

Geralmente no mesmo dia ou em até 24 horas após o pagamento.

</details>

<details>
<summary><i>Esse módulo é homologado?</i></summary>

Sim, esse módulo foi homologado tanto pela [Magento](https://marketplace.magento.com/moip-magento22.html#product.info.details.quality_report) como pela Wirecard.

</details>

<details>
<summary><i>Eu preciso solicitar homologação?</i></summary>

Não, esse módulo foi homologado tanto pela [Magento](https://marketplace.magento.com/moip-magento22.html#product.info.details.quality_report) como pela Wirecard.

</details>

<details>
<summary><i>Com qual versão esse módulo é compatível?</i></summary>

Nossa versão principal é compatível com **2.4+** no entanto há outros ramos que são compatíveis com **2.3**. Veja mais na página de instalação.

</details>