# Cadastro de clientes em Kotlin

Desenvolvi esta API para praticar o cadastro de clientes e endereços em Kotlin com Spring Boot. O projeto reúne operações REST, persistência em PostgreSQL e autenticação com Spring Security e JWT.

## Como o código está organizado

| Pasta | Responsabilidade |
| --- | --- |
| `input/controller` | Recebe as requisições HTTP e define os DTOs. |
| `service` e `output/gateway` | Reúnem os contratos e implementações das operações de clientes e endereços. |
| `entity` e `repository` | Definem as entidades e o acesso ao PostgreSQL com Spring Data JPA. |
| `security/jwtconfig` | Configura o login e os filtros de autenticação por token. |

É uma aplicação Spring Boot organizada em camadas, com Kotlin, Java 17, Gradle, Flyway e Springdoc/OpenAPI.

## Rotas declaradas

| Método e caminho | Operação |
| --- | --- |
| `POST /login` | Autenticar e obter um JWT. |
| `POST /api/v1/persons/person` | Cadastrar uma pessoa. |
| `GET /api/v1/persons/list-person` | Listar pessoas. |
| `GET /api/v1/persons/{idPerson}` | Consultar uma pessoa por ID. |
| `PUT /api/v1/persons/{idPerson}` | Atualizar uma pessoa. |
| `POST /api/v1/address/create-address` | Cadastrar um endereço. |
| `GET /api/v1/address/addressAll` | Listar endereços. |

## Execução local e estado do projeto

O módulo Gradle fica em [`cadastre-client-project/`](./cadastre-client-project). Use JDK 17. O `docker-compose.yml` configura PostgreSQL 15. A configuração local usa as portas `5433` para o banco e `8081` para a API.

O controlador de endereços tem dois métodos com o mesmo mapeamento `PUT /api/v1/address/update-address`, o que pode impedir a inicialização. Os caminhos de consulta e atualização de endereço também precisam declarar os IDs esperados pelos métodos. Após esses ajustes, os comandos previstos são `docker compose up -d` para o banco e `./gradlew bootRun` para a API, a partir da pasta do módulo. No Windows, use `gradlew.bat bootRun`.

## Testes

O projeto inclui um teste de carregamento do contexto Spring em `src/test/kotlin`. O comando Gradle é `./gradlew test`, ou `gradlew.bat test` no Windows. A cobertura HTTP dos controladores ainda precisa ser adicionada.
