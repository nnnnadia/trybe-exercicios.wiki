~~~typescript
class Employee {
  private static employeeCount = 0
  constructor(public name: string) {
    Employee.addEmployee();
  }

  private static addEmployee() {
    this.employeeCount += 1;
  }

  static get employees() {
    return this.employeeCount;
  }
}

console.log(Employee.employees);  // 0
const e1 = new Employee('Ronald');
console.log(Employee.employees);  // 1
const e2 = new Employee('Cíntia');
console.log(Employee.employees);  // 2
/*
Saída:
0
1
2
*/
~~~

##

#### [:arrow_left: Classe abstrata e método abstrato](./Classe-abstrata-e-método-abstrato) | [ :arrow_right:](./)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-9-programa%C3%A7%C3%A3o-orientada-a-objetos-poo-e-solid)