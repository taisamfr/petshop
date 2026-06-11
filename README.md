 PetShop

 Apresentação do Projeto

O sistema **PetShop** foi desenvolvido para auxiliar no gerenciamento de uma loja de produtos para animais de estimação.

A aplicação permite o cadastro e gerenciamento de usuários, administradores e produtos, facilitando o controle das informações do sistema.

 Funcionalidades Disponíveis

* Cadastro de usuários;
* Login de usuários;
* Cadastro de administradores;
* Cadastro de produtos;
* Consulta de produtos;
* Atualização de produtos;
* Exclusão de produtos;
* Gerenciamento de usuários pelo administrador.

---
 Tecnologias Utilizadas

O backend foi desenvolvido utilizando as seguintes tecnologias:

* Java
* Spring Boot
* Spring Data JPA
* Hibernate
* MySQL
* Maven
* Git
* GitHub

---

 Estrutura do Projeto

O projeto está organizado nas seguintes camadas:

```text
src/main/java
│
├── controller
├── service
├── repository
├── entity
├── config
└── dto
```

 Controller

Responsável por receber as requisições da API.

 Service

Contém as regras de negócio da aplicação.

 Repository

Responsável pela comunicação com o banco de dados.

 Entity

Representa as entidades e tabelas do banco.

 Config

Configurações gerais do sistema.

---

 Banco de Dados

 Nome do Banco

```sql
petshop_db
```

 Principais Tabelas

 Usuario

* id
* nome
* email
* senha

 Admin

* id
* nome
* email
* senha

 Produto

* id
* nome
* descricao
* preco
* quantidade

 Relacionamentos

-Um administrador pode gerenciar vários produtos.
-Usuários podem consultar e adquirir produtos cadastrados.

> Inserir aqui a imagem do DER/MER, caso disponível.

---

 Como Executar o Projeto

 1. Clonar o Repositório

```bash
git clone https://github.com/seu-usuario/petshop.git
```

 2. Acessar a Pasta

```bash
cd petshop
```

 3. Criar o Banco de Dados

```sql
CREATE DATABASE petshop_db;
```

 4. Configurar o application.properties

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/petshop_db
spring.datasource.username=root
spring.datasource.password=sua_senha

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

 5. Executar a Aplicação

```bash
mvn spring-boot:run
```

A API estará disponível em:

```text
http://localhost:8080
```



 Endpoints da API

 Usuários

| Método | Endpoint       | Descrição             |
| ------ | -------------- | --------------------- |
| POST   | /usuarios      | Cadastrar usuário     |
| GET    | /usuarios      | Listar usuários       |
| GET    | /usuarios/{id} | Buscar usuário por ID |
| PUT    | /usuarios/{id} | Atualizar usuário     |
| DELETE | /usuarios/{id} | Excluir usuário       |

 Administradores

| Método | Endpoint     | Descrição                   |
| ------ | ------------ | --------------------------- |
| POST   | /admins      | Cadastrar administrador     |
| GET    | /admins      | Listar administradores      |
| GET    | /admins/{id} | Buscar administrador por ID |

Produtos

| Método | Endpoint       | Descrição             |
| ------ | -------------- | --------------------- |
| POST   | /produtos      | Cadastrar produto     |
| GET    | /produtos      | Listar produtos       |
| GET    | /produtos/{id} | Buscar produto por ID |
| PUT    | /produtos/{id} | Atualizar produto     |
| DELETE | /produtos/{id} | Excluir produto       |

---

 Funcionalidades Implementadas

* Cadastro de usuários
* Cadastro de administradores
* Cadastro de produtos
* Consulta de produtos
* Atualização de produtos
* Exclusão de produtos
* Integração com banco de dados MySQL

---

 Desenvolvedor

Nome Completo: Seu Nome Completo

GitHub: https://github.com/seu-usuario

---

 📄 Licença

Projeto desenvolvido para fins acadêmicos.
