## Pré-Requisitos 
Para o software funcionar corretamente, é necessário instalar o [Composer](https://getcomposer.org/)- gerenciador de dependências e bibliotecas para softwares PHP.

## Instalação
Primeiro, execute o comando para clonar o projeto do GitHub:

**_git clone --branch multi-tenancy https://github.com/tecnologiacmbbauru/gestaodegabinete.git_**

Após clonar o repositório, acesse a pasta do sistema e instale todas as dependências, executando o comando:

**_composer install_**

## Banco de dados

Copie o arquivo _.env.example_, renomeie a cópia para **.env** e altere conforme as configurações do seu banco de dados:

> DB_CONNECTION=tenant

> DB_HOST=127.0.0.1

> DB_PORT=3306

> DB_DATABASE=gab_host

> DB_USERNAME=example_user

> DB_PASSWORD=example_password

**Atenção:** O campo _DB_CONECTION_ deve ser igual a _tenant_, os demais campos são configurações do seu banco de dados.

**Atenção:** Certifique-se de que o usuário do banco de dados, definido neste arquivo, tenha todas permissões necessárias (deve ser super usuário).


## Configurações para funcionamento do sistema
 Defina uma nova chave para o sistema (no arquivo .env), utilizando o comando:

 **_php artisan key:generate_**

Crie um link simbólico apontando para a pasta storage/app/public, onde são armazenados imagens e documentos do sistema, utilizando o comando:

**_php artisan storage:link_**

Crie as tabelas necessárias para o banco de dados do sistema, executando o comando:

**_php artisan migrate_**

Crie o usuário administrador do sistema, utilizando o comando:

**_php artisan db:seed_**

Acesse o sistema e efetue login utilizando **usuário:system / senha:system**. 

Após login, **troque a senha** e acesse o **Manual do Administrador** para conhecer o processo de criação dos Gabinetes e Usuários.

