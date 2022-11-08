# Pré-requisitos para instalação

## Instalação do NodeJS

O serviço foi testado no NodeJS versão 16.15. Instalar esta versão, ou versão LTS superior.
É necessário o NodeJS, e o [NPM](https://www.npmjs.com/), normalmente instalados juntos.

### Windows

Basta realizar o download do instalador no site do [NodeJs](https://nodejs.org/en/).

Caso haja dúvida se já possui node e o npm instalados, é possível verificar digitando `node -v` e `npm -v` no terminal. 
Se o node estiver instalado o comando `node -v` irá retornar v<version>, por exemplo "v18.12.1" (Deve ser igual ou superior 18.12.1). Se o npm estiver instalado o comando `npm -v`  irá retornar apenas <version>, por exemplo "8.19.2".

### Linux

Nas distribuições baseadas em Ubuntu, os repositórios das versões 16.04 e 18.04 não possuem a versão adequada para o sap. Sendo assim, é necessário adicionar repositórios adicionais por meio do recurso curl:

`sudo apt-get install curl`

`curl -sL https://deb.nodesource.com/setup_10.x | sudo bash -`

Em seguida, rodar o comando:

`sudo apt-get install nodejs`

Nas distribuições baseadas em CentOS, o repositório para versões 7 e 8 não possuem a versão adequada. De forma similar, os comandos necessários são:

`sudo yum install curl`

`curl -sL https://rpm.nodesource.com/setup_10.x | sudo bash -`

`sudo yum install nodejs`

## Instalação do PostgreSQL

É necessário que exista um banco de dados [PostgreSQL](https://www.postgresql.org/download/) instalado. Não necessariamente precisa ser na mesma máquina que o serviço, porém deve ser possível ter o acesso via rede. O serviço foi testado na versão 13.

## Configuração do proxy

Caso se utilize um servidor proxy pode ser necessário configurar as variáveis de proxy:

`SET HTTP_PROXY=http://{user}:{password}@{server}:{port}`

`SET HTTPS_PROXY=http://{user}:{password}@{server}:{port}`

## Instalação do PM2 de forma global

Se recomenda a utilização do [PM2](http://pm2.keymetrics.io/) para executar o serviço. Basta executar o comando `npm install pm2 -g`.

# Instalação

Realizar o download do repositório e extrair o conteúdo.

Navegar até a pasta que foi extraída e executar o comando `npm run install-all` para instalar todas as dependências. É necessário acesso à internet. Dependendo da rede pode ser necessário a configuração de proxy. Podem ocorrer avisos de vulnerabilidades nas dependências, porém é esperado.

Executar o comando `npm run build` para criação de uma _build_ do cliente web.

Executar o comando `npm run config` para configurar o serviço. Uma série de perguntas será feita e ao final o banco de dados PostgreSQL que persiste os dados do serviço e o arquivo de configuração _config.env_ serão criados. As seguintes perguntas serão feitas:
1. Qual é endereço de IP do banco de dados PostgreSQL?
2. Qual é a porta do banco de dados PostgreSQL?
3. Qual é o nome do usuário do PostgreSQL para interação com o Serviço de Autenticação (já existente no banco de dados e ser superusuario)?
4. Qual é a senha deste usuário do PostgreSQL?
5. Qual é o nome do banco de dados do Serviço de Autenticação?
6. Em qual porta será executado o Serviço de Autenticação?
7. Deseja criar o banco de dados do Serviço de Autenticação? (_responder sim em caso de primeira instalação_)
8. Qual é o nome que deseja para o usuário administrador do Serviço de Autenticação?
9. Qual é a senha que deseja para o usuário administrador do Serviço de Autenticação?
10. Confirme a senha para o usuário administrador do Serviço de Autenticação?

Caso a configuração já tenha sido feita (arquivo config.env já existe) retornará um erro. Caso já exista o banco e o usuário selecione que deseja criar um banco também retornará um erro.

O usuário criado nas perguntas 8, 9 e 10 é o administrador do Serviço de Autenticação, e é recomendado que seja apenas utilizado para criar os primeiros administradores no client web.

# Iniciando o serviço

Executar o comando `npm run start` para iniciar o serviço utilizando o PM2. Para monitoramento do serviço a lista básica de comandos pode ser encontrada em [PM2 Quick Start](https://pm2.keymetrics.io/docs/usage/quick-start/), porém de forma resumida os principais comandos são:

- `pm2 list`: lista todos os serviços sendo executados pelo PM2
- `pm2 log auth-server`: permite ver os logs gerados pelo serviço
- `pm2 stop auth-server`: finaliza o serviço
- `pm2 monit`: permite o monitoramento dos serviços executados pelo PM2

Após iniciar o serviço basta acessar `http://[IP]:[PORTA]` no navegador.