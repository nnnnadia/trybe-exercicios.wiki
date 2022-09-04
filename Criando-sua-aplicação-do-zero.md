#### Criando sua aplicação do zero

~~~bash
mkdir project-name project-name/src && cd project-name && code .
npm init -y
~~~

#### Instalando dependências

~~~bash
npm i express@4.17.1
npm i eslint@6.8.0 eslint-config-trybe-backend@1.0.1 -D
npm i nodemon -D
touch .eslintignore .eslintrc.json
~~~

~~~
// package.json

"start": "node src/server.js",
"dev": "nodemon src/server.js",
"lint": "eslint --no-inline-config --no-error-on-unmatched-pattern -c .eslintrc.json ."
~~~

~~~
// .eslintignore

node_modules
~~~

~~~
// .eslintrc.json
{
  "env": {
    "es2020": true
  },
  "extends": "trybe-backend",
  "rules": {
    "sonarjs/no-duplicate-string": ["error", 5]
  }
}
~~~

#### Git

~~~
git init && touch .gitignore
~~~

~~~
// .gitignore

node_modules
~~~

##

#### [Meu primeiro servidor Node.js :arrow_right:](./Meu-primeiro-servidor-Node.js)


#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#bloco-22-introdu%C3%A7%C3%A3o-ao-desenvolvimento-web-com-nodejs)