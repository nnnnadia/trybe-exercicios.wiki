### db.collection.insertOne()

De acordo com a documentação do MongoDB [:page_facing_up:](https://www.mongodb.com/docs/manual/reference/method/db.collection.insertOne/):point_left:
~~~javascript
db.collection.insertOne(
   <document>,
   {
      writeConcern: <document>
   }
)
~~~

### db.collection.insertMany()

De acordo com a documentação do MongoDB [:page_facing_up:](https://www.mongodb.com/docs/manual/reference/method/db.collection.insertMany/):point_left:
~~~javascript
db.collection.insertMany(
   [ <document 1> , <document 2>, ... ],
   {
      writeConcern: <document>,
      ordered: <boolean>
   }
)
~~~

##

#### [:arrow_left: Utilizando MongoDB com Docker](./Utilizando-MongoDB-com-Docker) | [Método find() :arrow_right:](./Método-find())

#### [🚀 Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-11-introdu%C3%A7%C3%A3o-ao-mongodb)
