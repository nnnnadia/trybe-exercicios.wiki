#### npm init

É utilizado para criar ou atualizar um pacote npm.

~~~bash
npm init -y
~~~

> Cria um arquivo `package.json` padrão.

Para o Node.js qualquer pasta contendo um arquivo `package.json` é um pacote.

#### npm run

Executa scripts configurados no `package.json`, estes são atalhos para tarefas relacionadas ao pacote atual.

~~~json
{
	"scripts": {
		"lint": "eslint ."
	}
}
~~~

~~~bash
npm run lint
~~~

#### npm start & npm test

São duas exceções da chave _scripts_ o _start_ e o _test_.

~~~json
{
	"scripts": {
		"start": "node index.js",
		"test": "echo \"Error: no test specified\" && exit 1"
	}
}
~~~

Não é preciso do run para rodar estes scripts.
~~~bash
npm start
npm test
~~~

#### npm install

Baixa e instala pacotes Node.js do NPM para o nosso projeto.

~~~bash
npm install somePackage
~~~

> Adiciona ao objeto `dependencies` do `package.json`.

~~~bash
npm install -D somePackage
~~~

> Adiciona ao objeto `devDependencies` do `package.json`, indiciando que o pacote em questão é necessário apenas no desenvolvimento e não na execução da aplicação.

~~~bash
npm install
~~~

> baixa e instala todos os pacotes listados nos objetos de `dependencies` e `devDependencies` do `package.json`

##

#### [:arrow_left: Módulos](./Módulos) | [Fluxo Assíncrono :arrow_right:](./Fluxo-Assíncrono)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-4-introdu%C3%A7%C3%A3o-ao-desenvolvimento-web-com-nodejs)