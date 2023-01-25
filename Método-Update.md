### db.collection.updateOne()

De acordo com a documentação do MongoDB [:page_facing_up:](https://www.mongodb.com/docs/manual/reference/method/db.collection.updateOne/):point_left:
~~~javascript
db.collection.updateOne(
   <filter>,
   <update>,
   {
     upsert: <boolean>,
     writeConcern: <document>,
     collation: <document>,
     arrayFilters: [ <filterdocument1>, ... ],
     hint:  <document|string>        // Available starting in MongoDB 4.2.1
   }
)
~~~

### db.collection.updateMany()

De acordo com a documentação do MongoDB [:page_facing_up:](https://www.mongodb.com/docs/manual/reference/method/db.collection.updateMany/):point_left:
~~~javascript
db.collection.updateMany(
   <filter>,
   <update>,
   {
     upsert: <boolean>,
     writeConcern: <document>,
     collation: <document>,
     arrayFilters: [ <filterdocument1>, ... ],
     hint:  <document|string>        // Available starting in MongoDB 4.2.1
   }
)
~~~

##

#### [Operador $size :arrow_right:](./Operador-$size)

#### [🚀 Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-11-introdu%C3%A7%C3%A3o-ao-mongodb)