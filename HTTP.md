O protocolo [HTTP](https://www.w3.org/Protocols/) é um importante protocolo utilizado na internet para realizar comunicação entre dois programas. O HTTP é um protocolo cliente-servidor, ou seja, cada ator da comunicação realiza um papel diferente. Dito isso, o cliente pode ser entendido como a parte que inicia ativamente a comunicação, já o servidor é a parte passiva que aguarda por conexões vindas do cliente.

No caso do HTTP, a comunicação ocorre através de pares de mensagens chamadas de `request` e `response`. O cliente é o responsável por fazer solicitações (request), enquanto o servidor responde (response) cada solicitação realizada pelo cliente.

Ao montar uma requisição, o cliente deve indicar explicitamente o endereço do recurso que deseja interagir. Esse endereçamento é feito através de um URL, detalhado a seguir.

#### URL
O [URL](https://pt.wikipedia.org/wiki/URL) - Uniform Resource Locator (Localizador Padrão de Recursos) é um padrão estabelecido que permite indicar o endereço de algum recurso no servidor. O URL possui o seguinte formato:
<img width="600" alt="url" src="https://github.com/lucioweb/express-routes/assets/101931121/5383c74a-09c8-4fe5-9a3a-b5056c72be8e">

1. A primeira parte do URL é conhecida como scheme e indica o protocolo a ser utilizado. 
1. Em seguida, é indicado o endereço do host (servidor). 
1. Após o host, é colocada a porta da comunicação indicada após o sinal de dois-pontos (:). 
1. Depois, tem-se o path, que indica o caminho para o recurso. 
1. Por fim, é possível indicar um conjunto de parâmetros ao servidor (após o caractere de "?"), sendo cada parâmetro separado pelo caractere "&".

Além do URL, outras informações são importantes para montar uma requisição HTTP. As seções seguintes detalham os dados necessários para as requisições e respostas.

#### MÉTODOS HTTP
Vários métodos podem ser utilizados na requisição HTTP. Cada método indica uma função a ser executada no servidor. Veja as opções:

* GET - requisita algum recurso específico;
* HEAD - idêntico ao GET, mas não retorna o corpo da resposta;
* POST - envia uma entidade a um recurso específico;
* PUT - substitui a entidade pelo corpo enviado;
* PATCH - aplica modificações parciais a um recurso;
* DELETE - remove um recurso específico.

#### REQUEST
O request é a requisição HTTP enviada pelo cliente ao servidor e que deve conter um conjunto de informações, conforme detalhamento:

<img width="400" alt="requestimg" src="https://github.com/lucioweb/express-routes/assets/101931121/6f149e70-3d91-4744-952f-0124662d18e6">

* Método - método HTTP desejado;
* Path - caminho do recurso;
* Protocolo e versão - versão do protocolo HTTP a ser utilizado na comunicação;
* Cabeçalho: Informações de controle enviada na requisição;
* Corpo: dDados que serão enviados (carga útil).

#### RESPONSE
O response é uma resposta a uma requisição enviada pelo servidor ao cliente e deve seguir um formato bem definido, conforme imagem abaixo.

<img width="400" alt="response" src="https://github.com/lucioweb/express-routes/assets/101931121/625d1821-c28f-4c14-97a2-0a6217cd5e94">

* Protocolo e versão : versão do protocolo HTTP a ser utilizado na comunicação;
* Response code : código de retorno que indica status da resposta;
* Cabeçalho: informações de controle enviada na requisição;
* Corpo: dados que serão enviados como resposta (carga útil)

#### RESPONSE CODE
Na resposta a uma requisição HTTP, há um campo importante chamado `response code` que indica o status da operação. Acompanhe os valores possíveis para esse campo:

* 1XX - resposta informativa indicada ao cliente;
* 2XX - indica sucesso;
* 3XX - indica ao cliente para redirecionar sua chamada ;
* 4xx - indica erro na requisição por parte do cliente;
* 5xx - indica erro no servidor ao tratar a requisição.