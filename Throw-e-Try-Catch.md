### Fluxo de Exceção

Confira o exemplo abaixo.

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

#### throw

Esta declaração lança uma exceção e o controle é passado para o próximo bloco catch, todas as instruções entre são ignoradas.

#### new

Cria uma instância de um tipo de objeto criado pelo usuário ou nativo que possuem uma função construtora.

#### Error

Cria um objeto de erro, além dos erros padrões que vêm embutidos, também é possível usar como objeto base para exceções definidas pelo usuário.

> ~~~javascript
> new Error([message[, fileName[, lineNumber]]]);
> ~~~
> - message (opcional): descrição do erro legível para humanos.
> - fileName (opcional): por padrão é o nome do arquivo contendo o código que chamou o construtor de `Error()`.
> - lineNumber (opcional): por padrão é o número da linha contendo a invocação do construtor `Error()`.

#### try...catch

As declarações try...catch delimitam um bloco de testagem e caso uma exceção seja lançada especifica uma resposta.

> ~~~javascript
> try {
>    try_statements
> }
> [catch (exception_var_1 if condition_1) {
>    catch_statements_1
> }]
> ...
> [catch (exception_var_2) {
>    catch_statements_2
> }]
> [finally {
>    finally_statements
> }]
> ~~~
> - try_statements: declarações a serem executadas.
> - catch_statements_1, catch_statements_2: declarações que são executadas se uma exceção é lançada no bloco `try`.
> - exception_var_1, exception_var_2: um identificador que leva um objeto exceção para uma cláusula `catch` associada.
> - condition_1: uma expressão condicional.
> - finally_statements: declarações que são executadas depois que a declaração try é completada. Essas declarações são executadas independentemente se uma exceção foi ou não lançada ou capturada.

##

#### [Objetos: Adicionando novas chaves :arrow_right:](./Objetos:-Adicionando-novas-chaves)

#### [🚀  Voltar](./home#bloco-7-introdução-à-javascript-es6-e-testes-unitários)
