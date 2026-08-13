# messager-chat

A [NestJS](https://nestjs.com) backend with PostgreSQL (via [Prisma](https://www.prisma.io)), fully containerized with Docker.

## Tech stack

- **[NestJS 11](https://nestjs.com)** — application framework
- **[Prisma 7](https://www.prisma.io)** + **PostgreSQL 16** — database & ORM (`pg` driver adapter)
- **[@nestjs/config](https://docs.nestjs.com/techniques/configuration)** — typed configuration, validated with Joi
- **[@nestjs/terminus](https://docs.nestjs.com/recipes/terminus)** — health checks
- **[@nestjs/swagger](https://docs.nestjs.com/openapi/introduction)** — OpenAPI docs at `/api/docs`
- **Docker / Docker Compose** — local dev and containerized runs

## Project structure

```
src/
├── common/
│   ├── filters/http-exception.filter.ts     # global exception filter
│   └── interceptors/logging.interceptor.ts  # request logging
├── config/
│   ├── configuration.ts                     # typed config (port, nodeEnv, database.url)
│   └── env.validation.ts                    # Joi schema for required env vars
├── generated/prisma/                        # generated Prisma Client (gitignored, do not edit)
├── health/                                  # GET /health
├── prisma/                                  # PrismaService / PrismaModule
├── app.controller.ts / app.module.ts / app.service.ts
└── main.ts
prisma/
└── schema.prisma                            # datasource, generator, models
```

## Prerequisites

- Node.js 22+
- Docker & Docker Compose (recommended — see below)
- A local PostgreSQL instance if you'd rather not use Docker for the database

## Setup

```bash
npm install
cp .env.example .env
```

Adjust `.env` if needed. `POSTGRES_PORT` defaults to `5433` on the host to avoid clashing with a Postgres instance already running on `5432` — change it if that's free on your machine.

## Running with Docker (recommended)

```bash
npm run docker:up      # build & start app + postgres + adminer, detached
npm run docker:watch   # (in dev) rebuild & restart the app on file changes
npm run docker:logs    # tail app logs
npm run docker:down    # stop everything
```

This starts:

| Service    | URL                     | Notes                                  |
| ---------- | ----------------------- | --------------------------------------- |
| `app`      | http://localhost:3000   | NestJS app                              |
| `postgres` | localhost:5433 → 5432   | Postgres 16, credentials from `.env`    |
| `adminer`  | http://localhost:8080   | DB admin UI (server: `postgres`)        |

One `Dockerfile` (multi-stage), one `docker-compose.yml` — no separate dev/prod files. `NODE_ENV` is read from `.env`, not baked into the image.

## Running locally (without Docker)

Point `DATABASE_URL` in `.env` at a reachable Postgres instance, then:

```bash
npx prisma generate
npm run start:dev
```

## Database (Prisma)

```bash
npm run prisma:generate        # regenerate the client after schema changes
npm run prisma:migrate:dev     # create & apply a migration in development
npm run prisma:migrate:deploy  # apply migrations in production
npm run prisma:studio          # browse the database
```

Define your models in [prisma/schema.prisma](prisma/schema.prisma), then run `prisma:migrate:dev`.

## Tests

```bash
npm run test       # unit tests
npm run test:e2e   # e2e tests (requires a reachable database, e.g. `docker compose up -d postgres`)
npm run test:cov   # coverage
```

## Other scripts

```bash
npm run build   # compile to dist/
npm run lint    # eslint --fix
npm run format  # prettier --write
```

## Health check

`GET /health` checks the app and database connectivity via Terminus:

```json
{ "status": "ok", "info": { "database": { "status": "up" } } }
```

## API docs (Swagger)

Every endpoint is listed at **http://localhost:3000/api/docs** while the app is running (raw OpenAPI JSON at `/api/docs-json`).

New controllers show up automatically — tag them for grouping and document routes as you add them:

```ts
@ApiTags('users')
@Controller('users')
export class UsersController {
  @Get()
  @ApiOperation({ summary: 'List users' })
  findAll() { ... }
}
```
