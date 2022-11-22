### Orientação a interfaces

Quando temos classes que implementam interfaces temos a separação da implementação e do contrato. Como uma interface não pode ser instanciada ela apenas dita os contratos a serem seguidos.

~~~typescript
interface Animal {
  name: string;
  age: number;
  getBirthDate(): Date;
}

class Bird implements Animal {
  constructor(public name: string, private birthDate: Date) { }

  get age() {
    var timeDiff = Math.abs(Date.now() - new Date(this.birthDate).getTime());
    return Math.floor(timeDiff / (1000 * 3600 * 24) / 365.25);
  }

  getBirthDate() { return this.birthDate; }

  fly() { console.log(`${this.name} está voando!`); }
}

const parrot = new Bird('Papagaio', new Date(Date.parse('Aug 16, 2015')));

console.log(parrot.age);  // 7
parrot.fly();  // Papagaio está voando!
~~~

##

#### [:arrow_left: Sintaxe de Herança](./Sintaxe-de-Herança) | [ :arrow_right:](./)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-9-programa%C3%A7%C3%A3o-orientada-a-objetos-poo-e-solid)