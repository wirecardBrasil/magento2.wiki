# Suporte a OSC's

No processo de pagamento com cartão de crédito realizamos a criptografia dos dados de cartão a partir de um javascript, para que isto ocorra é necessário que seja carregado em seu checkout a nossa biblioteca de criptografia. 

Atualmente a chamada para inclusão dessa biblioteca é feita pelo arquivo checkout_index_index.xml da pasta view/frontend/layout/ nela você verá em detalhes o name space do módulo de referência, que nesse caso onde é referenceBlock name="checkout.root" em referência ao checkout nativo do Magento. 

Para que nosso js seja incluído em seu OSC é necessário trocar essa referência para a do seu módulo. Você poderá ver detalhes dessa referência [aqui](https://github.com/moip/magento2/blob/master/view/frontend/layout/checkout_index_index.xml#L7).


