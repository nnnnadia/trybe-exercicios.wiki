### Comparando declarações if...else e operadores ternários

~~~javascript
if (condition) {
  expIfTruthy;
} else {
  expIfFalsy;
}

condition ? expIfTruthy : expIfFalsy;

// é possível encadear os blocos também

if (condition1) {
  expIfTruthy1;
} else if (condition2) {
  expIfTruthy2;
} else {
  expIfFalsy;
}

  condition1 ? expIfTruthy1
: condition2 ? expIfTruthy2
: expIfFalsy;
~~~

A ocasião dita qual uso é apropriado, via de regra o operador ternário é adequado enquanto melhorar a visibilidade.

##

#### [:arrow_left: Arrow Functions](./Arrow-Functions)

#### [:rocket: Voltar](./home#bloco-7-introdução-à-javascript-es6-e-testes-unitários)
