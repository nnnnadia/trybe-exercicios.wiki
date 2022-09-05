#### Parâmetros de rota
~~~
https://dominio.com/rota
~~~
> são portas de entrada para a nossa API<br/>
> `/rota` indica um caminho (_endpoint_, _path_)

~~~
https://dominio.com/rota/:parametro
// https://loja.com/produtos/638462
~~~
> `/:` é o indicador que vamos passar um dado para a rota<br/>
> `parametro` é a chave identificadora (geralmente id)

#### Parâmetros de consulta
~~~
/rota?var1=val1&var2=val2&varN=valN
~~~
> `?` é o indicador que vamos passar dados<br/>
> `&`é o separador<br/>
> `var1`, `var2` e `varN` são chaves identificadoras<br/>
> `val1`, `val2` e `valN` são seus respectivos valores

#### body

Usado para envio de dados sensíveis/sigilosos, utilizado principalmente em formulários e juntamente com outros artefatos, dá maior segurança para sua aplicação.

#### Hello world

~~~javascript
// src/app.js

// const express = require('express');

// const app = express();

app.get('/', (req, res) => res.status(200).json({ message: 'Olá Mundo!' }));

// module.exports = app;
~~~

##

#### [:arrow_left: Meu primeiro servidor Node.js](./Meu-primeiro-servidor-Node.js) | [C.R.U.D no Express :arrow_right:](./C.R.U.D-no-Express)


#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#bloco-22-introdu%C3%A7%C3%A3o-ao-desenvolvimento-web-com-nodejs)
