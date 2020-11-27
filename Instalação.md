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
<i>Para Magento 2.4+</i>
</summary>

```ssh
composer require moip/magento2:1.0.x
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