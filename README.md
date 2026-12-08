# API de Conta Bancária

API backend desenvolvida com Java e Spring Boot para praticar conceitos de validação, persistência de dados e segurança em aplicações REST. O projeto utiliza banco H2 e autenticação baseada em JWT.

## Tecnologias

- Java 17
- Spring Boot
- Spring Web MVC
- Spring Data JPA
- Spring Security
- JSON Web Token (JWT) — JJWT
- Bean Validation
- H2 Database
- Springdoc OpenAPI / Swagger UI
- Lombok
- Maven

## Conceitos aplicados

- Criação de endpoints HTTP para uma API REST.
- Persistência de dados com Spring Data JPA.
- Validação de dados de entrada.
- Autenticação e proteção de rotas com Spring Security.
- Geração e validação de tokens JWT.
- Uso do H2 Console para visualizar os dados durante o desenvolvimento.
- Documentação interativa da API com OpenAPI/Swagger.

## Como executar

1. Clone o repositório.
2. Abra o projeto em uma IDE com suporte a Maven e Java 17.
3. Verifique as configurações do banco H2 e da chave JWT no arquivo `application.properties`.
4. Execute a classe principal do Spring Boot.
5. Consulte a documentação OpenAPI/Swagger, caso habilitada na configuração da aplicação.

> **Atenção:** mantenha chaves JWT e credenciais fora do controle de versão em ambientes reais.

## Objetivo

Projeto acadêmico voltado ao aprendizado de desenvolvimento backend, autenticação stateless e validação de requisições em aplicações Java.

## Autor

Willian Gama Barbosa — [GitHub](https://github.com/wlln14)
