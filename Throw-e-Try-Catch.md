### Fluxo de Exceção

Confira o exemplo abaixo

~~~javascript
const soma = (num1, num2) => {
  try {
    if (typeof num1 !== 'number' || typeof num2 !== 'number') {
      throw new Error('Os valores devem ser numéricos');
    }
    return num1 + num2;
  } catch {
    throw error.message;
  }
}
~~~

##

#### [Template Literals :arrow_right:](./Template-Literals)

#### [🚀  Voltar](./home#bloco-7-introdução-à-javascript-es6-e-testes-unitários)
