### Renderizando dinamicamente
~~~javascript
const numbers = [42, 40, 59, 13];
const listItems = numbers.map((number) => <li>{number}</li>);

ReactDOM.render(
  <ul>{listItems}</ul>,
  document.getElementById('root')
);
~~~

### Chaves
As chaves permitem que o React saiba quais elemento sofreram alteração, quais foram adicionados ou removidos.

Na maioria das vezes é utilizado o id do objeto que fornece uma identidade estável ao elemento.

Chaves devem ser únicas apenas entre elementos irmãos.

~~~javascript
const numbers = [42, 40, 59, 13];
const listItems = numbers.map((number) => <li key={number.toString()}>{number}</li>);

ReactDOM.render(
  <ul>{listItems}</ul>,
  document.getElementById('root')
);
~~~

### Exercícios
- [exercício 1](https://github.com/nnnnadia/trybe-exercicios/commit/e53403ee9d59aa44d4fda62042c1668131be9e32)

##

#### [:arrow_left: Composição de Componentes](./Composição-de-Componentes) | [PropTypes :arrow_right:](./PropTypes)

#### [:rocket: Voltar](./home#bloco-10-introdução-à-react)
