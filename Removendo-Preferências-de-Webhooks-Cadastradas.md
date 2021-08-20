# Removendo preferências de webhooks

## Liste as atuais preferências
```ssh
bin/magento moip:webhooks:list
```
<details>
<summary>
<i>Exemplo de saída</i>
</summary>

```ssh
List All Preference
Preference ID: NPR-92N5548QP3FR Target Uri: https://url.com/moip/webhooks/accept
Finished
```
</details>

## Delete todas as preferências que foram listadas
```ssh
bin/magento moip:webhooks:delete NPR-92N5548QP3FR
```
<details>
<summary>
<i>Exemplo de saída</i>
</summary>

```ssh
Delete Preference
Deleted preference NPR-CKNUDNOID51M
Finished
```
</details>

## Você pode também manualmente definir as novas preferências:
```ssh
bin/magento moip:webhooks:set https://url.com/
```
<details>
<summary>
<i>Exemplo de saída</i>
</summary>

```ssh
Init Set Preference
Setting preferences for the domain: https://url.com/
Your preference for method accept has been successfully created: NPR-9QQZ5J9LLAUS
Your preference for method deny has been successfully created: NPR-O4S7E16WDRRK
Your preference for method refund has been successfully created: NPR-O9QZ9MAANP7B
Finished
```
</details>