### Criando um componente com Estado

Em um componente de classe basta chamar o constructor com o estado.

~~~javascript
class Lista extends React.Component {
  constructor(props) {
    super(props);
    this.state = { itensDaLista: [a, b, c] };
  }
  ...
}
~~~

Os componentes não têm acesso ao estado de outros componentes

##

#### [Introdução aos Eventos ➡️](./Introdução-aos-Eventos)

#### [🚀  Voltar](./home#bloco-11-componentes-com-estado-eventos-e-formulários-com-react)
