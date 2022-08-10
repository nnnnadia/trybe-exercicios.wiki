
#### RUN
~~~dockerfile
RUN <comando> <argumento1> <argumento2> <argumentoN>
~~~
Indica que comando deve ser executado durante a construção da imagem Docker, muito comum utilizar para instalação de dependências.

#### ENTRYPOINT

~~~dockerfile
ENTRYPOINT <comando> <argumento1> <argumento2> <argumentoN>
~~~
Indica que comando **deve** ser executado ao iniciar a imagem.

#### CMD

~~~dockerfile
CMD <comando> <argumento1> <argumento2> <argumentoN>
~~~
Indica que comando **pode** ser executado ao iniciar a imagem.

##

#### [⬅️ Criando imagens mais robustas](./Criando-Imagens-Mais-Robustas)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#bloco-19-docker-utilizando-containers)
