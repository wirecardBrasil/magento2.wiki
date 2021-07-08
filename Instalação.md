# Instalação
Temos 3 possibilidades de instalação do módulo:

1. Via Composer
2. Via Magento Marketplace
3. Manual

## Instalação via composer

Na pasta do projeto execute:
<details>
<summary>
<i>Para Magento 2.4+</i>
</summary>

```ssh
composer require moip/magento2
php bin/magento setup:upgrade
```
</details>

<details>
<summary>
<i>Para Magento 2.3.x</i>
</summary>

```ssh
composer require moip/magento2:1.1.x
php bin/magento setup:upgrade
```

</details>

Após a instalação pelo composer:

```sh
bin/magento setup:upgrade
bin/magento setup:di:compile
```
### Dica:
o comando:
```ssh 
composer clearcache
```
pode ser usado para limpar cache do composer. Em caso de erros na instalação acima, execute e tente novamente.

## Instalação via Magento Marketplace
Método válido apenas para versão 2.4.x

Adquira o módulo diretamente pelo site [Magento Marketplace](https://marketplace.magento.com/moip-magento22.html) após a aquisição (o módulo é gratuito) caso ainda não tenha você deverá [criar sua chave de acesso](https://marketplace.magento.com/customer/accessKeys/index/activeTab/tab-magento_2) após isso realize um acesso ssh ao seu servidor e na root do projeto execute

```sh
composer require moip/magento22
```

Atenção no repositório da Magento nosso módulo é chamado de **magento22** e não apenas **magento2**, como é o caso de quem instala via packagist 

Após a instalação pelo execute:

```sh
bin/magento setup:upgrade
bin/magento setup:di:compile
```

## Manual
Método válido apenas para as versões 2.3.x e 2.4.x

1. Crie a pasta app/code/Moip/Magento2

Na pasta principal de seu Magento (que geralmente é var/www/html, public_html), crie caso ainda não tenha, a pasta app/code/, e dentro dela a pasta Moip, navegue até essa pasta recém criada (app/code/Moip) e dentro dela crie a pasta Magento2, você ficará com a seguinte estrutura de pasta app/code/Moip/Magento2

2. Faça download de acordo com a versão usada:

[Magento 2.3.x](https://github.com/wirecardBrasil/magento2/archive/refs/heads/Magento@2.3.zip) 

[Magento 2.4.x](https://github.com/wirecardBrasil/magento2/archive/refs/heads/Magento@2.4.zip)

Descompacte o arquivo recebido.

3. Envie o conteúdo da pasta obtida no download para dentro da pasta Magento2 que você criou em app/code/Moip/Magento2

4. Você deverá registrar o módulo, rodando, também na pasta principal do sua Magento, o comando:

```sh
bin/magento setup:upgrade
bin/magento setup:di:compile
```