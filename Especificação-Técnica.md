# Introdução

Este documento visa detalhar o desenvolvimento da equipe L2. Explicaremos as rotas criadas no site e as funcionalidades presentes nele.
Utilizamos:


* **Java**
* **JavaScript**
* Frameworks **Springboot** e **VueJS**
* **HTML**
* **CSS**

##  Produtos

Nesta rota estão presentes os produtos disponíveis, com os seguintes dados:
* **Nome**
* **Categoria**
* **Preço**

É possível adicionar ou remover unidades dos produtos presentes na tela, digitando o valor ou usando as setinhas.

Clicar no botão _IR ATÉ O CARRINHO_ redireciona o usuário para a rota de Carrinho.

##  Carrinho

Nesta rota estão presentes os produtos disponíveis, com os seguintes dados:
* **Nome**
* **Quantidade**
* **Preço**

Nesta tela, podemos verificar os detalhes do pedido, junto do Valor Total.

Clicar no botão _CONTINUAR_ redireciona o usuário para o preenchimento dos Dados de Entrega.

## Dados de Entrega

Nesta tela, podemos inserir os dados da entrega do pedido, com os valores:

* **Nome do destinatário**
* **CEP**
* **Estado**
* **Cidade**
* **Bairro**
* **Endereço**
* **Número**
* **Complemento**

Clicar no botão _CONTINUAR_ redireciona o usuário para a seleção do Método de Pagamento.

## Método de Pagamento

Nesta tela, podemos escolher o método de pagamento do pedido, dentre as opções:

* **Débito**
* **Crédito**
* **Dinheiro**

É também possível escolher o Meio de Pagamento (por exemplo, Presencial). Atualmente existe apenas esta opção.

Clicar no botão _CONTINUAR_ redireciona o usuário para a tela de Resumo do pedido.

## Resumo do pedido

Nesta tela, está presente todas as informações escolhidas pelo usuário durante o processo do pedido:

### Dados da entrega
* **Nome**
* **CEP**
* **UF**
* **Cidade**
* **Bairro**
* **Endereço**
* **Nº**
* **Complemento**
### Forma de Pagamento
* **Método**
* **Meio**
### Itens do Pedido
* **Nome**
* **Quantidade**
* **Preço**
* **Valor Total**



