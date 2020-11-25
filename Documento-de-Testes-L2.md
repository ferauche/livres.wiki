# Testes Funcionais

Para realizar os testes Funcionais, foram utilizados o
**Selenium** e a linguagem **Ruby** com a gem do **Capybara**,
**Cucumber**, **Selenium Webdriver** e a gem **faker**.

* A do Capybara é utilizada para interagir com os elementos da página.
* Cucumber é uma gem de casos de testes, o famoso BDD (Behavior Driven Development), e trabalha muito bem junto com o Capybara.
 * A gem do Selenium Webdriver é basicamente para fazer a ligação com o executável do próprio selenium que é necessário baixar também.
* A gem do faker é para gerar dados aleatórios para inserir no formulário da compra.

Inicialmente o arquivo do cucumber (.feature), é utilizado
para escrever o BDD, pode também ser chamado de
roteiro de teste. Lá está descrito a funcionalidade, os
cenários e as etapas dos testes.

No arquivo do ruby (.rb) é onde programamos o bot do
Selenium para interagir com o site,  neste arquivo temos
as funções com os nomes de cada etapa que foi criada lá
no arquivo .feature, deixando mais organizado e mais fácil
de entender.


Para futuros testes caso queiram continuar com esta
ferramenta para teste, recomendo criar outro arquivo
.feature e .rb, para facilitar.

Nas pastas de testes do Selenium, há um vídeo onde eu
mostro e explico brevemente como o teste funciona e é
executado. 

**Qualquer dúvida** pode me procurar para tirar dúvidas: 

[https://www.linkedin.com/in/vin%C3%ADcius-matos-b2832238/](https://www.linkedin.com/in/vin%C3%ADcius-matos-b2832238/)

# Testes Unitários

Para a realização dos testes unitários, foram utilizados o
**JUnit5** e a linguagem **Java**, em conjunto do framework
**Mockito** e o **SpringBootTest**, ferramenta do framework
**Spring Boot**.

* **JUnit5** é uma biblioteca utilizada para a realização de testes em Java;
* **Mockito** é um framework utilizado para a realização de testes de forma isolada, separando o mesmo de dependências externas, como se estivéssemos simulando as mesmas;
* **SpringBootTest** é uma ferramenta utilizada para a realização de testes fornecida pelo framework SpringBoot. 

Foram realizados dois testes:

* **PedidoServiceImplTest.java**: Com o objetivo de testar a soma de produtos de um carrinho. Para isso, foi necessário ser mockado as classes _CarrinhoRepository_, _MetodoPagamentoRepository_ e _PedidoServiceImpl_, onde serão feitos os devidos testes. Foram criados produtos, cotações e carrinhos fictícios, com o intuito de dar prosseguimento aos testes. 
Ao adicionar os devidos carrinhos, associamos o mesmo com o CPF de um consumidor fictício, e ao testar chamamos uma função passando o CPF em questão, onde foi comparado o valor total esperado dos carrinhos criados, com o valor que o teste retornou.

* **CarrinhoServiceImplTest.java**: Com o objetivo de testar a rota de criação de um carrinho, foi necessário a utilização do _Autowired_ das classes _ConsumidorRepository_, _CotacaoRepository_, _CarrinhoRepository_, _ProdutoRepository_, _CarrinhoServiceImpl_ e _PreComunidadeRepository_, em conjunto do SpringBootTest, para poder fazer a simulação de um banco de dados. 
Foram criados pré comunidades, consumidores, produtos e cotação. E ao testar, chamamos uma função passando o CPF do cliente, onde foi constatado se a quantidade do produto criado, foi inserido corretamente na criação de um carrinho.

