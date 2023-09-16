Nesta aula, iremos criar um primeiro servidor web com Node.js. Para isso, acompanhe a videoaula e o passo a passo abaixo documentado.
Vamos iniciar o nosso projeto. Na pasta que deseja criar o projeto, execute o comando de inicialização do npm:

    $ npm init
Em seguida, será criado um arquivo package.json. Abra esse arquivo e crie o script de start, conforme exemplo abaixo:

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

Agora crie o arquivo Javascript `index.js` que será o ponto de entrada do programa com o seguinte conteúdo:

    const http = require('http')

    const server = http.createServer((req, res) => {
    console.log(req.url)
        res.writeHead(200, { 'Content-Type': "text/json" })
        res.write(JSON.stringify({ msg: "Hello World!!" }))
        res.end()
    })

    server.listen(8080, () => {
    console.log('Servidor pronto na porta 8080!')
    })

Nesse caso, o programa cria um servidor web na porta 8080 que responde qualquer requisição feita com sucesso. A biblioteca utilizada (http) é do próprio Node.js e por isso não é necessário instalar nenhum pacote adicional.

Para executar o programa, digite:

    $ npm start

Adicionando nodemon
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