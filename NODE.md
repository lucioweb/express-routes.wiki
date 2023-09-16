#### INICIANDO COM NPM
Na pasta que deseja criar o projeto, execute o comando de inicialização do npm:

    $ npm init

#### O `PACKAGE.JSON`
O comando `npm init` criará na estrutura do projeto um arquivo de nome `package.json`. Abra esse arquivo e acrescente o seguinte script: `"start": "node index.js"`.

    {
      "name": "aula03",
      "version": "1.0.0",
      "description": "",
      "main": "index.js",
      "scripts": {
      "start": "node index.js"
    },
      "author": "Gustavo",
      "license": "ISC",
    }

#### CRIANDO O ARQUIVO `index.js`
Agora crie o arquivo Javascript `index.js` que conterá o código necessário à inicialização do servidor, que será o ponto de entrada do programa e que terá o seguinte conteúdo:

    const http = require('http');
 
    const hostname = '127.0.0.1';
    const port = 3000;
 
    const server = http.createServer((req, res) => {
      res.statusCode = 200;
      res.setHeader('Content-Type', 'text/plain');
      res.end('Hello World');
    });
 
    server.listen(port, hostname, () => {
      console.log(`Server running at http://${hostname}:${port}/`);
    });

Nesse caso, o programa cria um servidor web na porta 8080 que responde qualquer requisição feita com sucesso. A biblioteca utilizada (http) é do próprio Node.js e por isso não é necessário instalar nenhum pacote adicional.
Para executar o programa, digite:

    $ npm start

#### INSTALANDO O NODEMON
Como vimos anteriormente, o nodemon aumenta a produtividade do desenvolvimento, visto que recarrega o sistema sempre que uma mudança no código é feita. Para adicioná-lo ao projeto, execute os seguintes passos:

    $ npm install --save-dev nodemon

Em seguida, edite o arquivo package.json para utilizar o nodemon:

    {
      "name": "aula03",
      "version": "1.0.0",
      "description": "",
      "main": "index.js",
      "scripts": {
      "start": "nodemon --exec node index.js"
    },
      "author": "Gustavo",
      "license": "ISC",
    }