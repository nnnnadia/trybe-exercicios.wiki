#### Tratando erros de forma síncrona

~~~javascript
const calcDivision = (num, div) => {
	if (div === 0) throw new Error('Não é possível dividir um número por zero.');
	const result = num / div;
	return result;
};

try {
	console.log('resultado: ' + calcDivision(2, 1));
} catch(err) {
	console.log('erro: ' + err.message);
}
~~~

#### A mesma função com Promise

~~~javascript
const calcDivision = (num, div) => {
	const promise = new Promise((resolve, reject) => {
		if (div === 0) reject(new Error('Não é possível dividir um número por zero.'));
		const result = num / div;
		resolve(result);
	});
	return promise;
}

calcDivision(2, 0)
	.then(result => console.log('resultado: ' + result))
	.catch(err => console.log('erro: ' + err.message));
~~~

#### async/await

~~~javascript
const  tryToDiv  =  async () => {
	try {
		console.log('Resultado: '  +  await  calcDivision(2, 1));
	} catch (error) {
		console.log('Erro: '  +  error.message);
	}
};

tryToDiv();
~~~

##

#### [:arrow_left: NPM](./NPM) | [Leitura e Escrita de Arquivos :arrow_right:](./Leitura-e-Escrita-de-Arquivos)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-4-introdu%C3%A7%C3%A3o-ao-desenvolvimento-web-com-nodejs)