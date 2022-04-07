### Definição
Quando uma chave em um objeto é chamado apenas por uma variável é um atalho para criar uma chave com o mesmo nome da variável e o valor da variável.
~~~javascript
const nome = 'Nádia';
const sobrenome = 'Dutra';
const nomeCompleto = {
  nome,
  sobrenome,
};

console.log(nomeCompleto); // { nome: Nádia, sobrenome: Dutra }
~~~

### Exercícios
- [exercício 1](https://github.com/nnnnadia/trybe-exercicios/commit/9ebb1ecf869ec2df516e5af991ea86bf791bb417)

##

#### [:arrow_left: Default Destructuring](./Default-Destructuring) | [Default Parameters  :arrow_right:](./Default-Parameters)

#### [🚀 Voltar](./home#bloco-8-higher-order-functions-do-javascript-es6)
