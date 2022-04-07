### Sintaxe
De acordo com a documentação do MDN [:page_facing_up:](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Array/find):point_left::
> ~~~javascript
> arr.find(callback(element [, index [, array]])[, thisArg]);
> ~~~
> #### Parâmetros
> - `callback`: <br>
> Função executada a cada iteração do array, recebendo três argumentos: 
> 	- `element`: <br>
> 	O elemento atual que está sendo processado no array.
> 	- `index` (opcional): <br>
> 	O índice do elemento atualmente sendo processado no array.
> 	- `array` (opcional): <br>
> 	O array sobre o qual `find` foi chamado.
> - `thisArg` (opcional): <br>
> Objeto usado como `this` quando executando o `callback`.
> #### Valor retornado
> O valor do primeiro elemento do array que satisfaz a função de teste fornecida; caso contrário, `undefined`.

Utilizando a mesma nomenclatura com arrow function:

~~~javascript
arr.find((element [, index [, array]]) => {
	// o que será executado em cada iteração
});
~~~

### Exercícios
- [findDivisibleBy3And5.js](https://github.com/nnnnadia/trybe-exercicios/blob/main/modulo1-fundamentos/bloco8-higher-order-functions-javascript-es6/dia8-2/B-array-find/findDivisibleBy3And5.js)
- [findNameWithFiveLetters.js](https://github.com/nnnnadia/trybe-exercicios/blob/main/modulo1-fundamentos/bloco8-higher-order-functions-javascript-es6/dia8-2/B-array-find/findNameWithFiveLetters.js)
- [findMusic.js](https://github.com/nnnnadia/trybe-exercicios/blob/main/modulo1-fundamentos/bloco8-higher-order-functions-javascript-es6/dia8-2/B-array-find/findMusic.js)

##

#### [:arrow_left: Array.forEach()](./Array.forEach()) | [Array.some() :arrow_right:](./Array.some())

#### [🚀 Voltar](./home#bloco-8-higher-order-functions-do-javascript-es6)
