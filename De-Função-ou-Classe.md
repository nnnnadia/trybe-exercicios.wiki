### Comparativo
A forma mais simples de definir um componente é escrevendo uma `função` JS:

~~~javascript
function SayHello(props) {
  return <h1>Hello, {props.name}</h1>;
}

// ou

const SayHello = (props) => (<h1>Hello, {props.name}</h1>);
~~~

Também é possível utilizando as `classes` do ES6:

~~~javascript
class SayHello extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
{
~~~

Ambos possuem recursos adicionais que serão discutidos posteriormente.

##

#### [Props :arrow_right:](./Props)

#### [:rocket: Voltar](./home#bloco-10-introdução-à-react)
