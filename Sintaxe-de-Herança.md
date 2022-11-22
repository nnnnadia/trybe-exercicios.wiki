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
}

const main = (animal: Animal) => {
  console.log(animal.age);
  // animal.walk();  error: Property 'walk' does not exist on type 'Animal'.
};

const tiger = new Mammal('Tigre', new Date(Date.parse('May 07, 2020'));

main(tiger);  // 2
tiger.walk();  // Tigre está andando!
~~~