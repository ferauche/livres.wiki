Os padrões GOF que utilizamos foi o Facade, esse padrão foi utilizado na nossa Services. 
O Padrão GOF foi utilizado em todas as classes com sufixo Services e ServiceImpl, a Service é uma interface que expõe o contrato, a ServiceImpl implementa esse contrato.
As funções implementadas pelos ServicesImpl abstraem o fluxo complexo que ocorre por trás de uma atividade.
Por exemplo, observe no projeto a Classe: LojaService, ela disponibiliza o contrato da função “listarProdutosDisponiveisCompraConsumidor”, que tem como objetivo trazer todos os produtos disponíveis para a compra de um consumidor. A LojaServiceImpl implementa esse contrato, abstraindo todo o fluxo complexo de obter esses produtos. 
O padrão de projeto não GOF utilizado foi o padrão do framework Spring Boot, onde a aplicação é dividida em quatro camadas: Controllers, Services, Implementações das Services e Repositories.
Controllers: Responsável por receber a requisição, valida-la, chamar serviços que vão executar as ações pedidas e responder a requisição apropriadamente. 
Services: Responsável por disponibilizar contratos de funções que abstraem um processo.
ServiceImpl: Responsável por implementar o contrato das Services.
Repository: Responsável por fazer toda e qualquer interação com o banco de dados.
(A classe LojaService pode ser encontrada na pasta “br.com.livresbs.livres.service” e a LojaServiceImpl “br.com.livresbs.livres.service.impl”).