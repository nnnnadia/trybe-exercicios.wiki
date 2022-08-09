
#### Antes de começar
~~~bash
# docker system prune [OPTIONS]
# as flags -af forçam a remoção de tudo

$ docker system prune -af
~~~
[:page_facing_up:](https://docs.docker.com/engine/reference/commandline/system_prune/):point_left:

#### Primeira imagem
~~~
FROM alpine:3.14
CMD ["echo", "olá submundo"]
~~~
- FROM: a partir de que imagem vamos começar a construção do Dockerfile.
- CMD: aceita uma lista de parâmetros que irão ditar comandos a serem executados (ou só os comandos `CMD echo "olá submundo"`).

#### Construindo uma imagem de um Dockerfile
~~~bash
# docker build [OPTIONS] PATH | URL | -

$ docker build -t uma-imagem .

# agora é possível criar um container através da nossa imagem
$ docker run --rm uma-imagem
~~~

##

#### [⬅️ Obtendo e removendo imagens](./Obtendo-e-Removendo-Imagens) | [Criando nosso primeiro servidor web ➡️](./Criando-Nosso-Primeiro-Servidor-Web)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#bloco-19-docker-utilizando-containers)

