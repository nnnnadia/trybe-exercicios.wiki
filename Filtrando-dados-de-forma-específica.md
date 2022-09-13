
~~~sql
SELECT column FROM table
WHERE column [operator] value;
~~~

~~~
-- OPERADOR - DESCRIÇÃO
=   IGUAL
>   MAIOR QUE
<   MENOR QUE
>=  MAIOR QUE OU IGUAL
<=  MENOR QUE OU IGUAL
<>  DIFERENTE DE
AND OPERADOR LÓGICO E
OR  OPERADOR LÓGICO OU
NOT NEGAÇÃO
IS  COMPARA COM VALORES BOOLEANOS (TRUE, FALSE, NULL)
~~~

~~~sql
SELECT * FROM table
WHERE column LIKE '%text_';
~~~
> % - zero, um ou nenhum caractere<br/>
> _ - um caractere

~~~sql
SELECT * FROM table
WHERE column IN ('ARRAY','OF','VALUES');
~~~

~~~sql
SELECT * FROM table
WHERE column BETWEEN 50 AND 120;
~~~
> Funciona com datas.

~~~sql
SELECT DATE(payment_date) FROM sakila.payment; -- YYYY-MM-DD
SELECT YEAR(payment_date) FROM sakila.payment; -- Ano
SELECT MONTH(payment_date) FROM sakila.payment; -- Mês
SELECT DAY(payment_date) FROM sakila.payment; -- Dia
SELECT HOUR(payment_date) FROM sakila.payment; -- Hora
SELECT MINUTE(payment_date) FROM sakila.payment; -- Minuto
SELECT SECOND(payment_date) FROM sakila.payment; -- Segundo
~~~

##

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#desenvolvimento-back-end-white_check_mark)
