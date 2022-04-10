### Como usar

As props são para os componentes como parâmetros são para funções.

Abstraindo os "como"s e "porque"s vamos entender como passar um dado para um componente e manipulá-lo. Quando chamamos um componente, por exemplo:

~~~javascript
<SayHello name="Nádia" lastName="Dutra" />
~~~

O React automaticamente nos retorna um objeto como este:

~~~javascript
props = {
  name: 'Nádia',
  lastName: 'Dutra',
};
~~~

E dentro do componente acessamos os valores da seguinte forma:

~~~javascript
class SayHello extends React.Component {
  render() {
    return <h2>{this.props.name} {this.props.lastName}<h2/>;
  }
}
~~~

### Exercícios
- [exercício 1](https://github.com/nnnnadia/trybe-exercicios/commit/8e196bdc1f0493ead851ddf1bc0e0cc16e8e9fe3)

##

#### [:arrow_left: De Função ou Classe](./De-Função-ou-Classe) | [Composição de Componentes :arrow_right:](./Composição-de-Componentes)

#### [:rocket: Voltar](./home#bloco-10-introdução-à-react)
