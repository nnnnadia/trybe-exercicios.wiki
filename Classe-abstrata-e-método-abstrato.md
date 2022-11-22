As classes abstratas não podem ser instanciadas.

Métodos abstratos só podem existir em classes abstratas, e eles devem ser implementados na subclasse.

A diferença aqui entre uma interface é que podemos optar pela implementação, o que na interface não é permitido.

~~~typescript
abstract class Animal {
  constructor(public name: string) { }
  abstract move(): void
}
class Bird extends Animal {
  move() { console.log(`${this.name} está voando.`); }
}
class Mammal extends Animal {
  move() { console.log(`${this.name} está andando.`); }
}
class Fish extends Animal {
  move() { console.log(`${this.name} está nadando.`); }
}
const a = new Fish('Tubarão');
const b = new Bird('Papagaio');
const m = new Mammal('Tatu');
const myMove = (animal: Animal) => {
  animal.move();
}
myMove(a);  // Tubarão está nadando.
myMove(b);  // Papagaio está voando.
myMove(m);  // Tatu está andando.
~~~

##

#### [:arrow_left: Sintaxe de Polimorfismo](./Sintaxe-de-Polimorfismo) | [ :arrow_right:](./)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-9-programa%C3%A7%C3%A3o-orientada-a-objetos-poo-e-solid)