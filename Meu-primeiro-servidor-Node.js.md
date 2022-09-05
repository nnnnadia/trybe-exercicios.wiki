#### Criando o servidor

~~~javascript
// src/app.js
const express = require('express');

const app = express();

module.exports = app;
~~~

~~~javascript
// src/server.js
const app = require('./app');

app.listen(3001, () => console.log('server running on port 3001'));
~~~

##

#### [:arrow_left: Criando sua aplicação do zero](./Criando-sua-aplicação-do-zero) | [Recebendo e tratando requisições :arrow_right:](./Recebendo-e-tratando-requisições)


#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#bloco-22-introdu%C3%A7%C3%A3o-ao-desenvolvimento-web-com-nodejs)
