#### Executando um novo container
~~~bash
# docker container run [OPTIONS] IMAGE[:TAG] [COMMAND] [ARG...]
# exemplos de flags:
# --name algum-nome (dar um nome específico ao container)
# --rm (auto-remover após execução)
# -d, --detach (executar em segundo plano)

$ docker container run alpine:3.14 echo "Hello World"
~~~
O Docker irá procurar pela imagem localmente, não encontrando ele buscará no Docker Hub e a executará após download.

#### Listando os containers
~~~bash
# docker container ls [OPTIONS]
# para visualizar os detalhes do container que foi criado teríamos que utilizar a flag -a

$ docker container ls -a
~~~

#### Removendo um container
~~~bash
# docker container rm [OPTIONS] CONTAINER [CONTAINER...]
# a flag -f remove containers em execução

$ docker container rm beautiful_nadia
$ docker container rm $(docker container ls -aq) --force # remove todos os containeres
~~~

#### Listando imagens
~~~bash
# docker images [OPTIONS] [REPOSITORY[:TAG]]

$ docker images
~~~

#### Obtendo ajuda
~~~bash
# docker [COMMAND] [SUBCOMMAND] --help
~~~

#### Forçando parada
~~~bash
# docker container stop [OPTIONS] CONTAINER [CONTAINER...]
# a flag -t indica quanto tempo esperar antes de parar o processo

$ docker stop -t 0 um_container
~~~

##

#### [⬅️ Conceitos Iniciais do Docker](./Conceitos-Iniciais-do-Docker) | [Comandos Avançados do Docker ➡️](./Comandos-Avançados-do-Docker)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#bloco-19-docker-utilizando-containers)