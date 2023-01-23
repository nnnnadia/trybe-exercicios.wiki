#### Download

Primeiro, vamos obter a imagem do Mongo

~~~bash
docker pull mongo:4
~~~

#### Instânciando

Para iniciar uma instância do Mongo Server

~~~bash
docker run --name <nome-do-container> -d mongo:4
~~~

Para acessar o container de um outro software, por exemplo, mapeie a porta 27017 do container para o seu localhost com `-p`

~~~bash
docker run --name <nome-do-container> -d -p 27017:27017 mongo:4
~~~

#### Utilizando via CLI

Basta executar o `mongo` ou `mongosh` no container

~~~bash
docker exec -it <nome-do-container-ou-id> mongo
~~~

~~~bash
docker exec -it <nome-do-container-ou-id> mongosh
~~~

##

#### [Insert :arrow_right:](./Insert)

#### [🚀 Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-11-introdu%C3%A7%C3%A3o-ao-mongodb)