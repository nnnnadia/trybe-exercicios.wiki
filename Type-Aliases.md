#### Ou apelidos de tipos
Um tipo declara e nomeia a forma de um objeto, seria então um nome para qualquer tipo.

~~~typescript
type Point = {
	x: number;
	y: number;
}

function printCoord(pt: Point): void {
	console.log(`A coordenada é ${x}, ${y}`);
}

printCoord({ x: 100, y: 100 });
~~~

#### Type Unions
Ou união de tipos, é uma forma de declarar tipos como uma união de conjuntos

~~~typescript
function imprimirCPF(cpf: number | string) {
	console.log(`Seu CPF é ${cpf}`);
}
imprimirCPF(11122233344);
imprimitCPF('111.222.333-44');
~~~

##

#### [:arrow_left: Tipos de Coleção](./Tipos-de-Coleção) | [ :arrow_right:](./)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-8-introdu%C3%A7%C3%A3o-ao-typescript)
