### O padrão **GOF** que utilizamos foi o **Facade**, implementado em nossas Services. 

***
Esse padrão foi utilizado em todas as classes com sufixo Services e ServiceImpl, sendo a Service uma interface que expõe o contrato e a ServiceImpl implementa esse contrato.


As funções implementadas pelos **ServicesImpl** abstraem o fluxo complexo que ocorre por trás de uma atividade, por exemplo: observe no projeto a Classe **LojaService** (localizada em _“br.com.livresbs.livres.service”_):

Esta classe disponibiliza o contrato da função _“listarProdutosDisponiveisCompraConsumidor”_ e que tem como objetivo trazer todos os produtos disponíveis para a compra de um consumidor.  A **LojaServiceImpl** (localizada em _“br.com.livresbs.livres.service.impl”_) implementa esse contrato e abstrai o fluxo de obter esses produtos. 

O padrão de projeto não GOF utilizado foi o padrão do framework **Spring Boot**, onde a aplicação é dividida em quatro camadas: _Controllers, Services, Implementações das Services e Repositories._

* **Controllers**: Responsável por receber e validar a requisição, chamando serviços que vão executar as ações pedidas e respondendo a requisição apropriadamente. 

* **Services**: Responsável por disponibilizar contratos de funções que abstraem um processo.

* **ServiceImpl**: Responsável por implementar o contrato das Services.

* **Repository**: Responsável por fazer toda e qualquer interação com o banco de dados.
