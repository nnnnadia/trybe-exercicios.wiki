### Sintaxe
De acordo com a documentação do MDN [:page_facing_up:](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach):point_left::
> ~~~javascript
> arr.forEach(callback(currentValue [, index [, array]])[, thisArg]);
> ~~~
> #### Parâmetros
> - `callback`: <br>
> Função para executar em cada elemento, recebendo três argumentos: 
> 	- `currentValue`: <br>
> 	O valor atual do elemento sendo processado no array.
> 	- `index` (opcional): <br>
> 	O índice do elemento atual sendo processado no array.
> 	- `array` (opcional): <br>
> 	O array que `forEach()` está sendo aplicado.
> - `thisArg` (opcional): <br>
> Valor a ser usado como `this` quando executar `callback`.
> #### Valor retornado
> `undefined`.

Utilizando a mesma nomenclatura com arrow function:

~~~javascript
arr.forEach((currentValue [, index [, array]]) => {
	// o que será executado em cada iteração
});
~~~

### Exercícios
- [sendEmails.js](https://github.com/nnnnadia/trybe-exercicios/blob/main/modulo1-fundamentos/bloco8-higher-order-functions-javascript-es6/dia8-2/A-array-foreach/sendEmails.js)

##

#### [Array.find() :arrow_right:](./array-find.md#arrayfind)

#### [🚀 Voltar](./home#bloco-8-higher-order-functions-do-javascript-es6)
