# CT Foco Ponto — API

API do **CT Foco Ponto**, sistema de controle de ponto e frequência para centro de treinamento (CT/academia): cadastro de usuários, registro de ponto, relatórios de frequência e área administrativa.

> Front-end: [ctfoco-ponto-frontend](https://github.com/joao-otavio62/ctfoco-ponto-frontend) · Demo: https://ctfoco-ponto-frontend.vercel.app

## Stack

- **C# / .NET 8** — ASP.NET Core Web API
- **Entity Framework Core** com **PostgreSQL** (Npgsql)
- **Autenticação JWT** (Bearer) e senhas com **BCrypt**
- **Swagger / OpenAPI** para documentação interativa
- **Docker** para empacotamento e deploy

## Estrutura

| Pasta | Responsabilidade |
|---|---|
| `Controllers/` | Endpoints HTTP (Auth, Ponto, Usuários, Relatórios) |
| `Services/` | Regras de negócio |
| `DTOs/` | Contratos de entrada e saída da API |
| `Models/` e `Enums/` | Entidades e tipos do domínio |
| `Data/` | `AppDbContext` e acesso a dados (EF Core) |
| `Migrations/` | Migrações do banco de dados |

## Como rodar localmente

Pré-requisitos: .NET SDK 8 e um banco PostgreSQL acessível.

Os segredos **não** ficam no repositório. Configure-os com user-secrets:

```bash
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Host=...;Database=...;Username=...;Password=..."
dotnet user-secrets set "Jwt:Key" "uma-chave-longa-e-aleatoria-com-pelo-menos-32-caracteres"
dotnet run
```

A API sobe com Swagger UI na raiz (ambiente de desenvolvimento) para explorar os endpoints.

## Variáveis de ambiente (produção)

| Variável | Descrição |
|---|---|
| `ConnectionStrings__DefaultConnection` | Connection string do PostgreSQL (ou `DATABASE_URL`) |
| `Jwt__Key` | Chave de assinatura dos tokens JWT (mín. 32 caracteres) |
| `Jwt__Issuer` / `Jwt__Audience` | Emissor e audiência dos tokens (opcional; há padrão no `appsettings.json`) |

## Autor

João Otávio Viana de Oliveira — [GitHub](https://github.com/joao-otavio62) · [LinkedIn](https://linkedin.com/in/joao-otavio62)
