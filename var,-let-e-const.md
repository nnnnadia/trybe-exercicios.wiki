### var
O *variable statement* possui algumas características inesperadas sobre seu escopo

~~~javascript
var x = 1;
function a() {
  y = 2;
  var z = 3;
}
a();
console.log(x, y); // 1 2
console.log(z); // throws ReferenceError
~~~

Com o var só é possível declarar uma variável globalmente ou no escopo da função.

~~~javascript
function b() {
  for (var w = 1; w < 4; w += 1) {
    console.log(w); // conta até 3
  }
  console.log('fora do for', w); // fora do for 4
}
b();
function c() {
  if (true) {
    var k = 0;
  }
  console.log('fora do if', k); // fora do if 0
}
c();
// k e w não existem no escopo global
~~~

#### Içamento (*Hoisting*)

Relação do JavaScript com as suas declarações, nos permite utilizar variáveis e funções antes das suas declarações.
~~~javascript
digaOi(); // Oi
function digaOi() {
  console.log('Oi');
}
~~~
Apesar do nome sugerir e o resultado produzido ser como se fosse, as declarações não são movidas para o início do arquivo, elas são salvas na memória durante a compilação

### let

let foi introduzido justamente para corrigir estes "erros" do escopo vazar, então diferentemente das declarações var, as declarações let possuem escopo de bloco (em outras palavras, existem dentro das chaves {} que estão).

### const

Também com escopo de bloco, mas são referências apenas de leitura para um valor. Por serem constantes a inicialização é obrigatória.

Existem algumas situações em que constantes podem ser alteradas:

~~~javascript
const d = {
  h: 'oi',
}
d.h = 'tchau' // legal
d = { h: 'tchau' } // ilegal
d = { i: 'nova chave' } // ilegal

const e = [1, 2, 3];
e.push(4); // legal
e = [1, 2, 3, 4]; // ilegal
~~~

##

#### [Template Literals :arrow_right:](./Template-Literals)

#### [🚀 : Voltar](./home#bloco-7-introdução-à-javascript-es6-e-testes-unitários)
