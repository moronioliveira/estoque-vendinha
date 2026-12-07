# 📦 API de Gestão de Estoque (A Vendinha)

API REST profissional desenvolvida para o gerenciamento completo de produtos em um cenário de varejo (CRUD). Este projeto foca em boas práticas de desenvolvimento Backend com Java e Spring Boot.

---

## 🚀 Tecnologias Utilizadas

Este projeto utiliza o que há de mais moderno no ecossistema Java:

* **JDK 21**: Aproveitando as últimas melhorias de performance da linguagem.
* **Spring Boot 3**: Framework base para a construção da API.
* **Spring Data JPA**: Para abstração da camada de persistência.
* **PostgreSQL**: Banco relacional de produtos.
* **Lombok**: Para um código mais limpo e produtivo.
* **Maven**: Gerenciador de dependências.

---

## 🛠️ Funcionalidades (Endpoints)

A API segue os padrões RESTful. Abaixo, os principais recursos:

| Método | Endpoint | Descrição | Status Code |
| :--- | :--- | :--- | :--- |
| **POST** | `/produtos` | Cadastra um novo produto | 201 Created |
| **GET** | `/produtos` | Lista todos os produtos | 200 OK |
| **GET** | `/produtos/{id}` | Busca um produto específico | 200 OK |
| **PUT** | `/produtos/{id}` | Atualiza dados de um produto | 200 OK |
| **DELETE** | `/produtos/{id}` | Remove um produto do estoque | 204 No Content |

## Arquitetura

```mermaid
flowchart LR
    C([Cliente]) -->|"HTTP /produtos"| CT["ProdutoController<br/>(rotas e status HTTP)"]
    CT --> SV["ProdutoService<br/>(regras: produto único, existência)"]
    SV --> RP["ProdutoRepository<br/>(Spring Data JPA)"]
    RP --> DB[("PostgreSQL")]
```

## Decisões de projeto (e por quê)

| Decisão | Motivo |
|---|---|
| **Camadas `controller → business → infraestructure`** | O controller só traduz HTTP; a regra mora no service; a persistência fica atrás de um repositório. |
| **Bloquear produto duplicado no service** | A regra vale para qualquer porta de entrada, não só para um endpoint. |
| **Status HTTP corretos (201, 200, 204)** | A API se comporta como o cliente espera de um REST. |
| **Spring Data JPA** | CRUD sem SQL manual; Lombok corta o boilerplate. |

## Como rodar localmente

Pré-requisitos: **JDK 21** e **PostgreSQL** (ou Docker). A senha do banco vem de variável de ambiente; nada de segredo fica no código.

```bash
docker run -d --name pg-estoque-vendinha -p 5432:5432 -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=db_estoque_vendinha postgres:16

git clone https://github.com/moronioliveira/estoque-vendinha.git
cd estoque-vendinha

export DB_PASSWORD=postgres        # obrigatória
# opcionais: DB_URL (padrão jdbc:postgresql://localhost:5432/db_estoque_vendinha) e DB_USER (padrão postgres)

./mvnw spring-boot:run             # http://localhost:8080
```

O Hibernate cria as tabelas na primeira execução (`ddl-auto=update`).

## Próximos passos

- [ ] Exceções de domínio com respostas HTTP (404/409) no lugar de `RuntimeException`.
- [ ] Controle de quantidade em estoque e testes automatizados.
