~~~typescript
class Animal {
  constructor(public name: string) { }
  move() { console.log(`${this.name} está se movendo.`); }
}

class Bird extends Animal {
  move() {
    super.move();
    console.log(`${this.name} está voando.`);
  }
}

class Mammal extends Animal {
  move() { console.log(`${this.name} está andando.`); }
}

const a = new Animal('Tubarão');
const b = new Bird('Papagaio');
const m = new Mammal('Tatu');

const myMove = (animal: Animal) => {
  animal.move();
}

myMove(a);  // Tubarão está se movendo.
myMove(b);  // Papagaio está se movendo. Papagaio está voando.
myMove(m);  // Tatu está andando.
~~~

##

#### [Classe abstrata e método abstrato :arrow_right:](./Classe-abstrata-e-método-abstrato)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-9-programa%C3%A7%C3%A3o-orientada-a-objetos-poo-e-solid)