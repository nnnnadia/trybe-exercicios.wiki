### Básico

Observe como podemos herdar métodos da Superclasse e criar novos na Subclasse

~~~typescript
class Animal {
  constructor(public name: string, private birthDate: Date) { }

  get age() {
    const timeDiff = Math.abs(Date.now() - new Date(this.birthDate).getTime());
    return Math.floor(timeDiff / (1000 * 3600 * 24) / 365.25);
  }
}

class Mammal extends Animal {
  walk() {
    console.log(`${this.name} está andando!`);
  }
  //  showBirthDate() {
  //    console.log(this.birthDate); // ERRO! birthDate é privado e não é visível pra subclasse Bird.
  //  }
}

const main = (animal: Animal) => {
  console.log(animal.age);
  // animal.walk();  error: Property 'walk' does not exist on type 'Animal'.
};

const tiger = new Mammal('Tigre', new Date(Date.parse('May 07, 2020'));

main(tiger);  // 2
tiger.walk();  // Tigre está andando!
~~~

### Protected
~~~typescript
class Animal {
  constructor(protected birthDate: Date) { } // Protected: classe filha pode ler e escrever, mas acessos externos não
}

class Bird extends Animal {
  showBirthDate() {
    console.log(this.birthDate); // Okay!
  }
}
~~~

### Super

~~~typescript
class Animal {
  constructor(protected birthDate: Date) { }
}

class Bird extends Animal {
  constructor(public name: string) {
    super(new Date());
  }
}
~~~

##

#### [Implementando interfaces :arrow_right:](./Implementando-interfaces)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-9-programa%C3%A7%C3%A3o-orientada-a-objetos-poo-e-solid)