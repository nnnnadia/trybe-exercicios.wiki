### $regex

De acordo com a documentação do MongoDB [:page_facing_up:](https://www.mongodb.com/docs/manual/reference/operator/query/regex/):point_left:
~~~javascript
{ <field>: { $regex: /pattern/, $options: '<options>' } }
{ <field>: { $regex: 'pattern', $options: '<options>' } }
{ <field>: { $regex: /pattern/<options> } }

// or even
{ <field>: /pattern/<options> }
~~~

##

#### [:arrow_left: Operador $expr](./Operador-$expr) | [Operador $mod :arrow_right:](./Operador-$mod)

#### [🚀 Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#se%C3%A7%C3%A3o-11-introdu%C3%A7%C3%A3o-ao-mongodb)