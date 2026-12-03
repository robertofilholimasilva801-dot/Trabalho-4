# Proffy API

API do **Proffy**, uma plataforma para conectar alunos e professores. O projeto fornece a base do backend, incluindo cadastro de usuários, persistência em PostgreSQL e documentação interativa da API.

## Tecnologias

- Node.js e TypeScript
- Fastify
- PostgreSQL
- Drizzle ORM e Drizzle Kit
- Zod
- Docker Compose

## Pré-requisitos

- [Node.js](https://nodejs.org/) (versão LTS recomendada)
- npm
- [Docker](https://www.docker.com/) e Docker Compose

## Como executar localmente

1. Clone o repositório e entre na pasta do backend.

   ```bash
   git clone <url-do-repositorio>
   cd backend
   ```

2. Instale as dependências.

   ```bash
   npm install
   ```

3. Crie seu arquivo de variáveis de ambiente a partir do exemplo.

   **PowerShell:**

   ```powershell
   Copy-Item .env.example .env
   ```

   **macOS/Linux:**

   ```bash
   cp .env.example .env
   ```

4. Inicie o PostgreSQL com Docker.

   ```bash
   docker compose up -d
   ```

5. Aplique as migrações no banco de dados.

   ```bash
   npm run db:migrate
   ```

6. Inicie a API em modo de desenvolvimento.

   ```bash
   npm run dev
   ```

A aplicação ficará disponível em `http://localhost:3333` e reiniciará automaticamente quando os arquivos TypeScript forem alterados.

## Variáveis de ambiente

Configure o arquivo `.env` com os valores necessários:

```env
COOKIE_SECRET="uma-chave-secreta-para-cookies"
DATABASE_URL="postgres://postgres:postgres@localhost:5432/proffy_database"
NODE_ENV="development"
JWT_TOKEN="uma-chave-secreta-para-tokens"
```

O `DATABASE_URL` acima corresponde ao banco criado pelo `docker-compose.yml`. Em ambientes compartilhados ou de produção, use segredos fortes e não versione o arquivo `.env`.

## Documentação da API

Com o servidor em execução, a documentação interativa OpenAPI pode ser acessada em:

```text
http://localhost:3333/docs
```

## Rotas

| Método | Rota | Acesso | Descrição |
| --- | --- | --- | --- |
| `POST` | `/users` | Pública | Cadastra um usuário (senha com hash Argon2). |
| `POST` | `/sessions` | Pública | Login: valida credenciais e devolve um token JWT. |
| `POST` | `/classes` | **Protegida** (`preHandler: [checkRequestJWT]`) | Cria uma aula com seus horários, associada ao usuário do token. |

### Autenticação

O token JWT é assinado no login com `{ sub: user.id, role: user.role }` e validade de 7 dias.
O hook `checkRequestJWT` (`src/routes/hooks/check-request-jwt.ts`) procura o token primeiro no
cookie `token` (web) e, se não existir, no header `Authorization` (mobile). Aceita o token puro ou
no formato `Bearer <token>`.

Em qualquer falha (sem token, inválido, expirado ou malformado) a resposta é **`401` com corpo vazio**.

Camadas de segurança de uma rota protegida: schema (Zod) → hook `checkRequestJWT` →
`getAuthenticateUserFromRequest` → handler.

> Observação: o Fastify valida o schema **antes** do `preHandler`. Por isso um `POST /classes` sem
> token só retorna `401` quando o corpo da requisição é válido.

### Exemplos de requisição

**Criar usuário** (`POST /users`)

```bash
curl -X POST http://localhost:3333/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Maria Silva","email":"maria@example.com","password":"senha-segura","whatsapp":"31999999999"}'
```

**Login** (`POST /sessions`). Com `x-platform: web` o token também é gravado em cookie httpOnly:

```bash
curl -i -X POST http://localhost:3333/sessions \
  -H "Content-Type: application/json" \
  -H "x-platform: web" \
  -d '{"email":"maria@example.com","password":"senha-segura"}'
```

Resposta (`200 OK`): `{ "token": "eyJhbGciOi..." }`

**Criar aula COM token** (`POST /classes`)

```bash
curl -i -X POST http://localhost:3333/classes \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <TOKEN>" \
  -d '{"subject":"Matemática","cost":80,"schedules":[{"week_day":1,"from":"09:00","to":"12:00"},{"week_day":3,"from":"14:00","to":"18:00"}]}'
```

Resposta (`201 Created`): `{ "classId": "uuid-da-aula" }`

**Criar aula SEM token**

```bash
curl -i -X POST http://localhost:3333/classes \
  -H "Content-Type: application/json" \
  -d '{"subject":"Matemática","cost":80,"schedules":[{"week_day":1,"from":"09:00","to":"12:00"}]}'
```

Resposta: `401 Unauthorized`, corpo vazio.

**Criar aula com token inválido**

```bash
curl -i -X POST http://localhost:3333/classes \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer token-invalido" \
  -d '{"subject":"Matemática","cost":80,"schedules":[{"week_day":1,"from":"09:00","to":"12:00"}]}'
```

Resposta: `401 Unauthorized`, corpo vazio.

## Comprovação dos cenários (http://localhost:3333/docs)

Para testar pelo `/docs`, faça o login, copie o token e informe-o em **Authentication → Bearer Token**.

| # | Cenário | Resultado esperado | Print |
| --- | --- | --- | --- |
| 1 | `POST /sessions` com credenciais válidas | `200` + token | _adicione o print em `docs/prints/01-login.png`_ |
| 2 | `POST /classes` com token válido | `201` + `classId` (aula associada ao usuário do token) | _`docs/prints/02-classes-com-token.png`_ |
| 3 | `POST /classes` sem token | `401`, corpo vazio, handler não executado | _`docs/prints/03-classes-sem-token.png`_ |
| 4 | `POST /classes` com token inválido ou expirado | `401`, corpo vazio | _`docs/prints/04-classes-token-invalido.png`_ |

## Scripts úteis

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Inicia a API em desenvolvimento, com recarregamento automático. |
| `npm run db:generate` | Gera migrações Drizzle a partir do schema. |
| `npm run db:migrate` | Executa as migrações pendentes no banco. |
| `npm run db:studio` | Abre o Drizzle Studio para inspecionar o banco. |

## Banco de dados

O schema atual contempla usuários, aulas, horários de aulas e conexões entre usuários. As definições estão em `src/database/schema.ts`, e as migrações geradas ficam na pasta `drizzle/`.
