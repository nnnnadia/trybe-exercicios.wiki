> A palavra chave do Docker é: **isolamento**.

### Arquitetura Docker
O Docker usa a arquitetura cliente-servidor; O Docker _client_ conversa com o Docker _daemon_, que faz o trabalho pesado de buildar, rodar e distribuir contêineres Docker. Outro cliente é o Docker Compose.

![arquitetura docker](https://docs.docker.com/engine/images/architecture.svg)

#### Docker daemon (dockerd)
Escuta pedidos do Docker API e gerencia objetos Docker como imagens, contêineres, redes e volumes.

#### Docker client
É a principal forma como os usuários interagem com o Docker. Quando usamos comandos como `docker run`, o client manda estes comandos para o dockerd que os executa. O comando `docker` usa a Docker API.

#### Docker Desktop
Aplicação que te permite buildar e compartilhar aplicações e micro serviços conteinerizados. O Docker Desktop inclui o **Docker daemon**, o **Docker client**, **Docker compose**, **Docker Content Trust**, **Kubernetes** e **Credential Helper**.

#### Docker registries
Uma Docker registry armazena imagens Docker. O Docker Hub é uma registry pública e o Docker a utiliza por padrão para pesquisar por imagens. Também é possível utilizar uma registry privada.

#### Objetos Docker
##### Imagens
Uma imagem é um template apenas de leitura com instruções de como criar um container. Geralmente uma imagem é baseada em outra com alguma configuração adicional.
##### Container
É uma instância executável de uma imagem. Você pode criar, rodar, parar, mover ou deletar um container usando a Docker API ou CLI.
Você pode conectar um container a um ou mais redes, agregar armazenamento ou até criar uma nova imagem baseada no estado atual.
Por padrão um container é isolado dos outros containers e da máquina hospedeira.

### Referências 
- [Docker overview](https://docs.docker.com/get-started/overview/)

##

#### [⬅️ [Instalação do Docker](https://github.com/nnnnadia/trybe-exercicios/wiki/Instalacao-do-docker)] | [Comandos basicos do Docker :arrow_right:](./comandos-basicos-do-docker)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#bloco-19-docker-utilizando-containers)