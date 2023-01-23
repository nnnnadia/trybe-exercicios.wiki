### db.collection.deleteOne()

De acordo com a documentação do MongoDB [:page_facing_up:](https://www.mongodb.com/docs/manual/reference/method/db.collection.deleteOne/):point_left:
~~~javascript
db.collection.deleteOne(
   <filter>,
   {
      writeConcern: <document>,
      collation: <document>,
      hint: <document|string>        // Available starting in MongoDB 4.4
   }
)
~~~

### db.collection.deleteMany()

De acordo com a documentação do MongoDB [:page_facing_up:](https://www.mongodb.com/docs/manual/reference/method/db.collection.deleteMany/):point_left:
~~~javascript
db.collection.deleteMany(
   <filter>,
   {
      writeConcern: <document>,
      collation: <document>
   }
)
~~~

##

#### [:arrow_left: Método sort()](./Método-sort())

#### [🚀 Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-11-introdu%C3%A7%C3%A3o-ao-mongodb)