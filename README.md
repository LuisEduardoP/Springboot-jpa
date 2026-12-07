# Course - API REST com Spring Boot e JPA

API REST de um sistema de pedidos (e-commerce) desenvolvida com **Spring Boot** e **Spring Data JPA**. O projeto pratica o mapeamento objeto-relacional, os relacionamentos entre entidades, a arquitetura em camadas e o tratamento de exceções.

## Sumário

- [Tecnologias](#tecnologias)
- [Modelo de domínio](#modelo-de-domínio)
- [Arquitetura](#arquitetura)
- [Pré-requisitos](#pré-requisitos)
- [Como executar](#como-executar)
- [Perfis e banco de dados](#perfis-e-banco-de-dados)
- [Endpoints](#endpoints)
- [Tratamento de exceções](#tratamento-de-exceções)
- [Testes](#testes)
- [Autor](#autor)

## Tecnologias

- Java 25
- Spring Boot 4.1.2
- Spring Web MVC
- Spring Data JPA / Hibernate
- H2 Database (perfil de teste)
- MySQL (opcional, via XAMPP)
- Maven (Maven Wrapper incluído)

## Modelo de domínio

| Entidade | Descrição |
|----------|-----------|
| `User` | Cliente do sistema |
| `Order` | Pedido feito por um usuário, com status definido por `OrderStatus` |
| `OrderItem` | Item do pedido (produto, quantidade e preço), com chave composta (`OrderItemPK`) |
| `Payment` | Pagamento associado a um pedido |
| `Product` | Produto à venda |
| `Category` | Categoria de produtos |

Relacionamentos:

- Um usuário possui vários pedidos (1 para N).
- Um pedido possui vários itens (1 para N) e, opcionalmente, um pagamento (1 para 1).
- Um produto pertence a várias categorias, e uma categoria agrupa vários produtos (N para N).
- Um item de pedido liga um pedido a um produto, por meio da chave composta `OrderItemPK`.

## Arquitetura

O projeto segue a arquitetura em camadas: o **resource** (controller) recebe a requisição, o **service** aplica as regras de negócio e o **repository** acessa o banco de dados.

```
src/
├── main/
│   ├── java/com/project/course/
│   │   ├── CourseApplication.java
│   │   ├── Config/              # Configuração do perfil de teste (carga de dados)
│   │   ├── entities/            # Entidades JPA
│   │   │   ├── enums/           # OrderStatus
│   │   │   └── pk/              # Chave primária composta (OrderItemPK)
│   │   ├── repositories/        # Interfaces Spring Data JPA
│   │   ├── services/            # Regras de negócio
│   │   │   └── exceptions/      # ResourceNotFoundException
│   │   └── resources/           # Controllers REST
│   │       └── exceptions/      # Handler global de erros e StandardError
│   └── resources/
│       ├── application.properties
│       └── application-test.properties
└── test/
    └── java/com/project/course/
        └── CourseApplicationTests.java
```

## Pré-requisitos

- JDK 25 instalado
- Git

Não é necessário instalar o Maven, pois o projeto inclui o Maven Wrapper (`mvnw`).

## Como executar

1. Clone o repositório:

```bash
git clone https://github.com/LuisEduardoP/Springboot-jpa.git
cd Springboot-jpa
```

2. Execute a aplicação:

```bash
# Linux/Mac
./mvnw spring-boot:run

# Windows
mvnw.cmd spring-boot:run
```

3. Acesse `http://localhost:8080`. Por exemplo, `http://localhost:8080/users` lista os usuários cadastrados.

Também é possível importar o projeto em uma IDE (STS, IntelliJ ou VS Code) e executar a classe `CourseApplication`.

## Perfis e banco de dados

O projeto usa **Spring Profiles**. O perfil ativo por padrão é `test` (`spring.profiles.active=test` em `application.properties`), que utiliza o banco em memória **H2**. Os dados de exemplo são criados na inicialização e perdidos ao encerrar a aplicação.

As consultas SQL geradas pelo Hibernate aparecem formatadas no console.

### Console do H2

Com a aplicação rodando, acesse `http://localhost:8080/h2-console` e preencha:

| Campo | Valor |
|-------|-------|
| JDBC URL | `jdbc:h2:mem:testdb` |
| User Name | `sa` |
| Password | *(vazio)* |

### Usando MySQL (XAMPP)

Para persistir os dados em um banco MySQL:

1. Adicione o driver no `pom.xml`:

```xml
<dependency>
    <groupId>com.mysql</groupId>
    <artifactId>mysql-connector-j</artifactId>
    <scope>runtime</scope>
</dependency>
```

2. Abra o XAMPP e inicie o módulo **MySQL**.
3. Acesse `http://localhost/phpmyadmin` e crie um banco chamado `course`.
4. Crie o arquivo `src/main/resources/application-dev.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/course
spring.datasource.username=root
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

5. Execute com o perfil `dev`:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

> No XAMPP, o usuário padrão é `root` e a senha vem vazia. Em outros ambientes, use credenciais próprias e variáveis de ambiente. Nunca envie senhas reais para o repositório.

## Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/users` | Lista todos os usuários |
| GET | `/users/{id}` | Busca um usuário por id |
| GET | `/products` | Lista todos os produtos |
| GET | `/products/{id}` | Busca um produto por id |
| GET | `/categories` | Lista todas as categorias |
| GET | `/categories/{id}` | Busca uma categoria por id |
| GET | `/orders` | Lista todos os pedidos |
| GET | `/orders/{id}` | Busca um pedido por id |

Exemplo de requisição:

```bash
curl http://localhost:8080/users/1
```

## Tratamento de exceções

Quando um recurso não é encontrado, o serviço lança a exceção `ResourceNotFoundException`. Um handler global converte essa exceção em uma resposta HTTP padronizada, no formato da classe `StandardError`, com informações como o status, a mensagem de erro e o caminho da requisição.

Exemplo: `GET /users/999` retorna o status `404 Not Found` com o corpo em JSON.

## Testes

```bash
./mvnw test
```

## Autor

**Luis Eduardo**
[GitHub](https://github.com/LuisEduardoP)
