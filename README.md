# Stack

A production-ready monorepo starter for building full-stack applications with **Next.js**, **NestJS**, **pnpm**, **Turborepo**, and **Docker**.

Designed to be used as a starting point for Payable projects and other TypeScript-based applications.

## ✨ What's Included

- **Next.js 16** — React web application
- **NestJS** — Backend API
- **PostgreSQL + Prisma** — Database and ORM, with migrations
- **Swagger / OpenAPI** — API documentation
- **API versioning, Helmet, rate limiting** — `/api/v1` URI versioning, security headers, request throttling
- **Standardized error responses** — global exception filter with correlation IDs
- **pnpm workspaces** — Monorepo package management
- **Turborepo** — Build and task orchestration
- **TypeScript** — Shared TypeScript configuration
- **ESLint** — Shared linting configuration
- **Shared UI package** — Reusable React components
- **Docker / Docker Compose** — API, web, and Postgres services
- **Node.js 22** — Common runtime across local development and containers
- **Husky + commitlint + Changesets** — Git hooks, conventional commits, versioning
- **GitHub Actions CI** — Lint, typecheck, build, and test on every push/PR

## 🚀 Getting started

```bash
pnpm install
cp .env.example apps/api/.env   # adjust DATABASE_URL etc. as needed
docker compose up -d postgres   # or point DATABASE_URL at your own Postgres
pnpm --filter api prisma:migrate
pnpm dev
```

- API: http://localhost:3001/api/v1 (Swagger docs at `/docs`)
- Web: http://localhost:3000

## 📦 Database & migrations

- Schema: `apps/api/prisma/schema.prisma`
- Create a migration: `pnpm --filter api prisma:migrate --name <change>`
- Apply migrations in CI/production: `pnpm --filter api prisma:deploy`

## 🧰 Repo conventions

- Commits follow [Conventional Commits](https://www.conventionalcommits.org/) (enforced by commitlint).
- Run `pnpm changeset` to record a change before merging a PR that should trigger a release.
- Pre-commit hooks run lint-staged (formatting + linting) automatically via Husky.

## 📁 Project Structure

```text
.
├── apps/
│   ├── api/                       # NestJS API
│   │   ├── src/
│   │   ├── test/
│   │   ├── nest-cli.json
│   │   ├── tsconfig.json
│   │   └── tsconfig.build.json
│   │
│   └── web/                       # Next.js application
│       ├── app/
│       ├── public/
│       ├── next.config.ts
│       └── tsconfig.json
│
├── packages/
│   ├── eslint-config/             # Shared ESLint configuration
│   ├── typescript-config/         # Shared TypeScript configuration
│   └── ui/                        # Shared React UI components
│
├── docker/
│   ├── api.Dockerfile
│   └── web.Dockerfile
│
├── docker-compose.yml
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── turbo.json
└── README.md
```
