#### Antes de começar
~~~bash
# docker system prune [OPTIONS]
# as flags -af forçam a remoção de tudo

$ docker system prune -af
~~~
[:page_facing_up:](https://docs.docker.com/engine/reference/commandline/system_prune/):point_left:

#### Construção da imagem
~~~
FROM httpd:2.4
COPY index.html /usr/local/apashe2/htdocs/
EXPOSE 80
CMD ["httpd-foreground"]
~~~
- COPY: copia arquivos do caminho \<src\> para a pasta de destino \<dest\> (alternativamente temos o ADD que faz download e descompacta os arquivos).
- EXPOSE: indica que a imagem poderá receber conexões pelo número da porta que for informado. 

#### Subindo o servidor
~~~bash
$ docker build -t um-servidor .
$ docker run --rm -d -p 1234:80 um-servidor

# a flag -p publica no host a porta de um container
~~~
Então com a porta exposta como declaramos no Dockerfile podemos quebrar o isolamento do container associando a uma porta do hospedeiro.

##

#### [⬅️ Criando nossa primeira imagem Docker](./Criando-Nossa-Primeira-Imagem-Docker) | [Criando imagens mais robustas ➡️](./Criando-Imagens-Mais-Robustas)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#bloco-19-docker-utilizando-containers)

