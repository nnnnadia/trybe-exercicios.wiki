
#### Antes de começar
~~~bash
# docker system prune [OPTIONS]
# as flags -af forçam a remoção de tudo

$ docker system prune -af
~~~
[:page_facing_up:](https://docs.docker.com/engine/reference/commandline/system_prune/):point_left:

#### Arquivos iniciais

- config.toml
~~~
name = "Meu site em Hugo"
~~~

- index.html
~~~html
<!DOCTYPE html>
   <html>
      <head>
      <title>{{ .Title }}</title>
      <meta http-equiv="Content-Type" content="text/html; charset=utf-8">
   </head>
   <body>
      <h1>{{ .Title }}</h1>
      {{ .Content }}
   </body>
</html>
~~~

- _index.md
~~~markdown
---
title: Meu site em Hugo
---

Meu conteúdo super interessante!
~~~

- Dockerfile

~~~dockerfile
FROM nginx:1.21-alpine AS primeiro-estagio
WORKDIR /site

COPY config.toml config.toml
COPY index.html /site/layouts/index.html
COPY _index.md /site/content/_index.md

RUN apk add hugo
RUN hugo --minify --gc
RUN mv /site/public/* /usr/share/nginx/html

ENTRYPOINT ["nginx", "-g", "daemon off;"]
~~~

- AS: durante a _build_ podemos estar em estágios diferentes e pode ser interessante nomeá-los, neste caso `primeiro-estagio`.
- WORKDIR: indica para o Docker a pasta atual de trabalho dentro da imagem.
- RUN: indica que o comando à frente deve ser executado imediatamente, durante o processo de _build_.
- ENTRYPOINT: indica para o Docker qual comando deve ser executado ao iniciar o contêiner. (parecido com o RUN, não é mesmo?)

#### Novo container a partir da imagem
~~~bash
$ docker build -t site-hugo .
$ docker run -p 1234:80 -d --name meu-container site-hugo
~~~
A página HTML é exibida em `http://localhost:1234`.
~~~bash
docker rm -f meu-container
~~~
Lembre-se de remover o container.

##

#### Criando imagens mais robustas

~~~dockerfile
FROM alpine:3.14 AS primeiro-estagio
WORKDIR /site

COPY config.toml config.toml
COPY index.html /site/layouts/index.html
COPY _index.md /site/content/_index.md

RUN apk add hugo
RUN hugo --minify --gc

FROM nginx:1.21-alpine AS segundo-estagio
COPY --from=primeiro-estagio /site/public/ /usr/share/nginx/html
ENTRYPOINT ["nginx", "-g", "daemon off;"]
~~~
Cada estágio é como uma imagem Docker intermediária

#### [⬅️ Criando nosso primeiro servidor web](./Criando-Nosso-Primeiro-Servidor-Web) | [RUN vs. ENTRYPOINT vs. CMD ➡️](./RUN-vs.-ENTRYPOINT-vs.-CMD)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#bloco-19-docker-utilizando-containers)
