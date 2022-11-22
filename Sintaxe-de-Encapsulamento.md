~~~typescript
class Person {
  constructor(
    private name: string, // default public
    private _weight: number,
    private _age: number,
    readonly height: number,
  ) { }

  getWeight() {  // access through personObject.getWeight()
    return this._weight;
  }

  get age() {  // access through personObject.age
    return this._age;
  }

  set age(newValue: number) {
    if (newValue >= 0 && newValue < 200) {
      this_age = newValue;
    }
  }

  birthday() {
    this._age += 1;
  }
}
~~~

##

#### [:arrow_left: Introdução](./Introdução)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-9-programa%C3%A7%C3%A3o-orientada-a-objetos-poo-e-solid)