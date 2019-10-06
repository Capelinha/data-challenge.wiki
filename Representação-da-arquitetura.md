# Representação da arquitetura

Para desenvolver o projeto serão utilizados dois modelos de arquitetura, um no desenvolvimento da API REST e outro no desenvolvimento da aplicação front-end. 

No desenvolvimento da API REST será utilizado uma arquitetura sem servidor com o framework serverless em linguagem javascript.

![](https://i.imgur.com/dOUnkc6.png)

A implementando da arquitetura serverless será realizada na Amazon Web Service em node.js na versão 10. Essa arquitetura foi escolhida pois facilita a criação de apps em um ambiente onde não é necessário se preocupar com servidores e por ser de fácil escalabilidade.

Para a coleta dos dados será utilizado a biblioteca do Selenium para javascript. O Selenium é uma ferramenta de testes automatizados em aplicações web pelo browser. Os scrapers utilizarão o selenium webdriver ligado ao Google Chrome.
A escolha do selenium se deve ao fato de que em algumas das páginas a execução do javascript é indispensável, como no Google Maps. 

A extração dos dados será realizada por um conjunto de funções Lambda da AWS.  Cada portal a ser acessado terá uma função lambda associada. Uma função lambda é um serviço da computação sem servidor que executa códigos em resposta a eventos. 
 Os dados serão salvos em tabelas do DynamoDB. O DynamoDB é um serviço de banco de dados não relacional orientado a chave-valor ou a documentos totalmente gerenciado pela Amazon.

![](https://i.imgur.com/0am3xoO.jpg)

O processo de scrape começa por uma chamada HTTP no recurso da API responsável por cadastrar uma nova pessoa. A função lambda responsável pelo cadastro salva os dados em uma tabela de pessoas e publica uma mensagem em um tópico SNS. 
O SNS também é um serviço da AWS que se encarrega do envio de mensagens  do tipo “Muitos para Muitos” onde ao publicar uma mensagem em um tópico, todos os assinantes do tópico recebem a mensagem.
                                                                                 
Dessa forma, ao publicar os dados de uma pessoa, todas as funções lambda responsáveis por pesquisar os dados nas páginas recebem a mensagem e executam a respectiva lógica para obtenção e armazenamento dos dados em tabelas do DynamoDB.
Para obter a foto de Street View de um endereço, a função lambda que obtiver um endereço pode publicá-lo em outro tópico SNS e a função especializada em pesquisar no Google Maps obterá a foto, salvando o resultado da pesquisa em uma tabela do Dynamo e salvando o arquivo de imagem em um bucket no Amazon Simple Storage Service (Amazon S3). 
O Amazon S3 é um serviço de armazenamento de objetos que oferece escalabilidade, disponibilidade de dados, segurança e performance.

O Site que será utilizado pelo ministério público consiste de uma interface simples. Para requisitar uma pesquisa por alguém basta preencher um formulário com algumas informações básicas sobre o indivíduo, além de escolher que informações de quais portais são necessárias para essa pesquisa. 

Ao preencher o formulário e clicar em adicionar, a pesquisa entrará para a lista de pesquisas a serem feitas e as informações serão levadas até os scrappers para que possam extrair os dados das várias fontes. Na lista será possível visualizar as pesquisas a partir das mais recentes exibindo o nome da pessoa, o progresso da pesquisa (se todos os scrappers já obtiveram resultados), seu status, a confiabilidade das informações obtidas e algumas opções.
As opções são: ocultar a pesquisa; refazer a pesquisa do zero; editar as informações que devem ser pesquisadas e seus portais; e visualizar o relatório com as informações obtidas. O site será web desenvolvido em JAVA usando o framework Spring MVC.

# Relatório
No relatório final, serão mostradas todas as informações obtidas pelos scrapers a partir dos dados solicitados. Será possível visualizar fotos e mapas dos endereços obtidos. Os dados serão organizados de acordo com sua categoria e não separados por portais, assim fica mais fácil comparar dados que deveriam ser similares entre portais. O relatório também indicará pontos que precisam de atenção devido à incongruências entre portais ou análises que indicam algo que pode estar errado.

# Aplicativo
Nosso aplicativo será desenvolvido em Xamarin para permitir acessibilidade a partir de qualquer sistema operacional. O aplicativo terá como finalidade permitir que os relatórios sejam acessados em qualquer lugar e situação pelos usuários permitidos, porém será necessário ter uma conexão de internet para acessar as informações atualizadas.
Ele contará com uma lista das pesquisas feitas pelo ministério público de forma similar à lista disponível no site, porém ela terá somente a opção de visualizar o relatório. O relatório nativo do aplicativo terá informações resumidas para fácil visualização, mas o relatório completo também estará disponível em PDF. Também haverão diversos filtros de pesquisas para facilitar a seleção do indivíduo necessário.  
