Podemos dizer que o tipo `any` é o conjunto de todos os tipo possíveis de serem representados, todos os outros tipos são variações dele.
![conjunto de tipo em TypeScript; imagem retirada do Course da Trybe](https://content-assets.betrybe.com/prod/Imagem%20que%20demonstra%20a%20divis%C3%A3o%20de%20tipos%20na%20linguagem%20TypeScript.png)
#### Tipos Primitivos

- boolean: true/false
- number: valor numérico
- string: sequência de caracteres armazenados como unidades de código UTF-16 Unicode
- void: indica ausência de valor/retorno
- null e undefined: são subtipos de todos os outros tipos

~~~typescript
let yes: boolean = true;
let x: number = 42;
let abc:string = 'abc';
function sayHello(): void {
	console.log('Hello world');
}
let nullValue = null;
let undefinedValue = undefined;
~~~

##

#### [:arrow_left: Introdução ao TSConfig](./Introdução-ao-TSConfig) | [ :arrow_right:](./)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-8-introdu%C3%A7%C3%A3o-ao-typescript)