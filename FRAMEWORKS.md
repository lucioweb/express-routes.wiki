Algumas tarefas comuns no desenvolvimento web não são suportadas diretamente pelo Node. Se você quiser que a sua aplicação possua diferentes verbos HTTP (por exemplo GET, POST, DELETE, PUT, etc), que gerencie requisições de diferentes URLs ("rotas"), apresente arquivos estáticos ou utilize templates para mostrar as respostas (response) de maneira dinâmica, você terá apenas duas opções. 

1. Escrever o código por conta própria; ou 
1. Utilizar um [web framework](https://developer.mozilla.org/pt-BR/docs/Learn/Server-side/Express_Nodejs/Introduction#web_frameworks), como o Express.

> **Nota:**
> Essa flexibilidade do Express é uma espada de dois gumes. Há pacotes de middleware para resolver quase qualquer problema ou requisito ao longo do desenvolvimento, mas utilizar os pacotes corretos para cada situação às vezes se torna um grande desafio. Não há "caminho certo" para estruturar um aplicativo. Muitos exemplos que você encontra na Internet não são bons ou mostram apenas uma pequena parte do que você precisa fazer para desenvolver uma aplicação web completa.

Veja o excelente artigo do MDN sobre [frameworks opnativos/não opnativos](https://developer.mozilla.org/pt-BR/docs/Learn/Server-side/Express_Nodejs/Introduction#web_frameworks)
