#### INICIANDO COM NPM
Na pasta que deseja criar o projeto, execute no terminal o comando de inicialização do npm:

    $ npm init

#### CRIANDO O ARQUIVO `app.js`
Agora crie o arquivo Javascript `app.js` que conterá o código necessário à inicialização do servidor, que será o ponto de entrada do programa, com o seguinte conteúdo:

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

Nesse caso, o programa cria um servidor web na porta 8080 que responde qualquer requisição feita com sucesso. A biblioteca utilizada (http) é do próprio Node.js e por isso não é necessário instalar nenhum pacote adicional. Agora, execute seu servidor web usando `node app.js`. Visite `http://localhost:3000` e você verá uma mensagem dizendo "Hello World". Para executar o programa, digite no terminal:

    $ node app.js

#### O `PACKAGE.JSON`
O comando `npm init` criará na estrutura do projeto um arquivo de nome `package.json`. Abra esse arquivo e acrescente o seguinte script: `"start": "node app.js"`.

    {
      "name": "node_server",
      "version": "1.0.0",
      "description": "Servidor com Node nativo",
      "main": "app.js",
      "scripts": {
      "start": "node app.js"
    },
      "author": "Lúcio Lemos",
      "license": "MIT",
    }

Agora, execute seu servidor web digitando no terminal: `start app.js`. Visite `http://localhost:3000` e você verá uma mensagem dizendo "Hello World". Para executar o programa, digite:

    $ start app.js

#### INSTALANDO O NODEMON
O nodemon é uma biblioteca para Node que aumenta a produtividade durante o desenvolvimento, visto que recarrega o sistema sempre que uma mudança no código é feita. Para adicioná-lo ao projeto, execute os seguintes passos:

    $ npm install --save-dev nodemon

Em seguida, edite o arquivo `package.json` e acrescente ao script `"dev": "nodemon --exec node app.js"`.

    {
      "name": "node_server",
      "version": "1.0.0",
      "description": "Servidor com Node nativo",
      "main": "app.js",
      "scripts": {
      "start": "node app.js",
      "dev": "nodemon --exec node app.js"
    },
      "author": "Lúcio Lemos",
      "license": "MIT",
    }

Agora, execute seu servidor web digitando no terminal: `npm run dev`. Visite `http://localhost:3000` e você verá uma mensagem dizendo "Hello World". Para executar o programa, digite:

    $ npm run dev