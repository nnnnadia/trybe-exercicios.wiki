### Desinstale versões anteriores
~~~script
sudo apt-get remove docker* containerd runc
~~~

### Instalando dependências iniciais
~~~script
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
~~~

### Adicionando a chave pública do repositório Docker em nossa máquina
~~~script
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
~~~

### Adicionando o repositório remoto na lista do apt
~~~script
echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
~~~

### Instalando o Docker
~~~script
sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io
~~~

### Adicionando seu usuário ao grupo de usuários Docker
Para evitar o uso do sudo nos comandos docker.
~~~script
sudo groupadd docker

sudo usermod -aG docker $USER

newgrp docker
~~~

### Inicie o Daemon do Docker
O Daemon é um serviço que fica no background esperando comandos da CLI, entretanto este serviço deve ser iniciado para que esteja sempre disponível.
Para consultar o estado atual:
~~~script
sudo systemctl status docker
~~~
Caso esteja inativo (stop/waiting/inactive):
~~~script
sudo systemctl start docker
~~~
Para o Daemon iniciar no boot:
~~~script
sudo systemctl enable docker
~~~

### Valide a instalação
~~~script
docker run hello-world
~~~

##

#### [Conceitos iniciais do Docker :arrow_right:](./conceitos-iniciais-do-docker)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#bloco-19-docker-utilizando-containers)
