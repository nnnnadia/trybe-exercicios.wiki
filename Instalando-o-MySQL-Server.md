### Utilizando no Docker
[MySQL no Docker](https://github.com/tryber/sd-021-a-live-lectures/tree/mysql-install)

### Instalação

~~~bash
sudo apt update

sudo apt install mysql-server

mysql --version
~~~

### Configuração

~~~bash
sudo mysql_secure_installation
~~~

O prompt vai pedir uma confirmação e definição de uma senha.

~~~
Remove anonymous users? Y
Disallow root login romotely? Y
Remove test database and access to it? N
Reload privilege tables now? Y
~~~

Acessando o MySQL como usuário root:

~~~bash
$ sudo mysql -u root -p
Enter password: # a senha que configuramos anteriormente
mysql>
~~~

Criando um novo usuário e configurando para não precisar usar o sudo:

~~~mysql
CREATE USER 'nome-de-usuario'@'localhost'IDENTIFIED BY 'senha-do-usuario';
GRANT ALL PRIVILEGES ON *.* TO 'nome-de-usuario'@'localhost';
FLUSH PRIVILEGES;
~~~
~~~bash
$ mysql -u nome-de-usuario -p
Enter password: # senha-do-usuario
mysql>
~~~

### Status

~~~bash
# virificar status
sudo systemctl status mysql

# começar
systemctl start mysql

# parar
systemctl stop mysql
~~~

### Inicialização

~~~bash 
# desabilita inicialização do servidor junto com o sistema
sudo systemctl disable mysql

# para iniciar o servidor
sudo systemctl start mysql
~~~

### Desinstalação

~~~bash
# remova todos os pacotes instalados
sudo apt-get remove mysql-server mysql-client mysql-common

# remova os arquivos de dependências que não são mais necessários e as
# versões antigas dos arquivos de pacotes
sudo apt-get autoremove
sudo apt-get autoclean

# remova os arquivos do mysql que podem ter ficado para trás
sudo rm -rf /var/li/mysql
sudo rm -rf /etc/mysql
~~~

##

#### [:arrow_left: Constraints, Chaves Primárias e Estrangeiras](./Constraints,-Chaves-Primárias-e-Estrangeiras) | [MySQL na Linha de Comando :arrow_right:](./MySQL-na-Linha-de-Comando)

#### [:rocket: Voltar](https://github.com/nnnnadia/trybe-exercicios/wiki#desenvolvimento-back-end-white_check_mark)

