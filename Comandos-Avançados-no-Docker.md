
#### Executando comandos em um container ativo
~~~bash
# docker exec [OPTIONS] CONTAINER COMMAND [ARG...]

$ docker exec -it um-container sh
~~~

#### Exibindo logs
~~~bash
# docker logs [OPTIONS] CONTAINER

$ docker logs um-container
~~~

#### Mostrar processos correndo em um container
~~~bash
# docker top CONTAINER [ps OPTIONS]

$ docker top meu-container
~~~

#### Remover containers parados
~~~bash
# docker container prune [OPTIONS]

$ docker container prune
~~~

##

#### [⬅️ Comandos Basicos do Docker](./Comandos-Basicos-do-Docker)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#bloco-19-docker-utilizando-containers)
