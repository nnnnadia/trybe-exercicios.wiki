Tudo em `app.js`.

#### Listando itens
~~~javascript
const listaDeCompras = [
	{
		id: 1,
		nome: 'cenoura',
		quantidade: 10,
	},
	{
		id: 2,
		nome: 'chocolate',
		quantidade: 2,
	},
];
~~~

~~~javascript
app.get('/lista', (req, res) => res.status(200).json({ listaDeCompras }));
~~~

#### Cadastrando novo item
~~~javascript
app.post('/lista', (req, res) => {
	const novoItem = { ...req.body };
	listaDeCompras.push(novoItem);

	res.status(201).json({ ultimoItem: novoItem })
});
~~~
> `?` é o indicador que vamos passar dados
> `&`é o separador
> `var1`, `var2` e `varN` são chaves identificadoras
> `val1`, `val2` e `valN` são seus respectivos valores

#### Editando um item

~~~javascript

app.put('/lista/:id', (req, res) => {
  const { id } = req.params;
  const { quantidade } = req.body;
  const updatedItemPosition = listaDeCompras.findIndex(item => item.id === Number(id));
  listaDeCompras[updatedItemPosition].quantidade = quantidade;
  res.status(200).json({ listaDeCompras[updatedItemPosition] });
});
~~~

#### Deletando um item

~~~javascript
app.delete('/lista/:id', (req, res) => {
  const { id } = req.params;
  const arrayPosition = teams.findIndex(item => item.id === Number(id));
  listaDeCompras.splice(arrayPosition, 1);

  res.status(200).end();
});
~~~

##

#### [:arrow_left: Recebendo e tratando requisições](./Recebendo-e-tratando-requisições) | [ :arrow_right:](./)


#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#bloco-22-introdu%C3%A7%C3%A3o-ao-desenvolvimento-web-com-nodejs)
