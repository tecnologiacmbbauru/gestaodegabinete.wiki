# Instalação

## Pré Requisitos 
Para funcionamento do software precisasse ter instalado o [Composer](https://getcomposer.org/)- gerenciador de dependências e bibliotecas para softwares PHP.
## Instalação
Para instalar, basta você clonar o projeto do GitHub:

_git clone --branch multi-tenancy https://github.com/tecnologiacmbbauru/gestaodegabinete.git_

Navegar até a pasta com a instalação e rodar o comando:

_composer install_

## Banco de dados
Então copie o arquivo **.env.example** e renomeei a cópia para **.env**.

Neste arquivo você vai configurar as configurações do seu banco de dados:

> DB_CONNECTION=tenant

> DB_HOST=127.0.0.1

> DB_PORT=3306

> DB_DATABASE=gab_host

> DB_USERNAME=example_user

> DB_PASSWORD=example_password

**Atenção:** O campo _BD_CONECTION_ deve ser igual a _tenant_, os demais campos são suas configurações pessoais do seu banco de dados.

**Atenção:** O usuário e senha neste arquivo devem ter todos privilégios do sistema

