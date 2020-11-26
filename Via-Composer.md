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
