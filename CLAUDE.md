# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Moodly is an emotion diary (감정 일기) backend API. The project uses **NestJS + TypeScript + TypeORM + PostgreSQL** with npm as the package manager. The primary language for user-facing strings (error messages, validation messages) is Korean.

## Common Commands

```bash
# Development server with hot-reload
npm run start:dev

# Production build
npm run build

# Run production build
npm run start:prod

# Seed database with test data
npm run seed

# Run all unit tests
npm run test

# Run a single test file
npm run test -- --testPathPattern=entry.service

# Run E2E tests
npm run test:e2e

# Generate NestJS resource (module + controller + service + DTOs)
nest generate resource <name>

# TypeORM migrations
npx typeorm migration:generate -d src/config/data-source.ts src/database/migrations/<MigrationName>
npx typeorm migration:run -d src/config/data-source.ts
```

## Architecture

NestJS modular architecture with global `/api` prefix on all routes. Swagger docs available at `/api/docs` in development.

### Module Structure

- **auth** — Signup, login, JWT issuance, social OAuth (Google/Kakao). Uses Passport strategies (`jwt.strategy.ts`, `google.strategy.ts`, `kakao.strategy.ts`). `JwtAuthGuard` protects authenticated endpoints.
- **user** — Profile CRUD, password change, account deletion. User entity has UUID PK, unique email, bcrypt-hashed password.
- **entry** — Diary entry CRUD with date-range filtering. Each entry has one emotion (enum), optional memo (500 chars max), optional weather, and many-to-many tags. Unique constraint on `(userId, date)` — one entry per user per day.
- **tag** — Tag management with find-or-create semantics. Unique constraint on `(userId, name)`. Linked to entries via `entry_tags` join table.
- **stats** — Read-only analytics: emotion summary, emotion trend over time, tag statistics. Uses TypeORM QueryBuilder for aggregation.
- **common** — Shared infrastructure: `@CurrentUser()` decorator, `HttpExceptionFilter`, `TransformInterceptor`, `Emotion` enum.
- **config** — Database config (`database.config.ts`), data source for migrations (`data-source.ts`).

### Entity Relationships

```
User 1:N Entry
User 1:N Tag
Entry N:M Tag (via entry_tags join table)
```

All entities use UUID primary keys. User deletion cascades to entries and tags.

### Emotion Enum

10 values: `PROUD`, `ANGRY`, `SAD`, `HAPPY`, `JOY`, `CALM`, `TIRED`, `ANXIOUS`, `MEH`, `GLOOMY`

### Global Middleware

- `ValidationPipe` with whitelist + transform (strips unknown fields, auto-validates DTOs)
- `HttpExceptionFilter` — uniform error response shape: `{ statusCode, message, error, timestamp }`
- `TransformInterceptor` — wraps success responses: `{ data, statusCode }`
- `helmet` for security headers
- `@nestjs/throttler` for rate limiting (stricter on login endpoints)
- CORS restricted to `FRONTEND_URL` env var

### Authentication Flow

JWT-based via `@nestjs/passport`. Tokens issued on signup/login, validated on each request via `JwtAuthGuard`. Social login (Google, Kakao) creates or links users by email with a `provider` field.

### Key Conventions

- All data queries must filter by `userId` to enforce ownership isolation
- Passwords stored with `bcrypt.hash(password, 10)`
- `synchronize: true` for development only; migrations for production
- Environment variables loaded via `@nestjs/config` (global)
- Error messages in Korean for user-facing validation

### API Endpoints

All under `/api` prefix. Auth endpoints (`signup`, `login`, OAuth) are public. Everything else requires `Authorization: Bearer <jwt>`.

| Group | Endpoints |
|-------|-----------|
| Auth | `POST signup`, `POST login`, `GET me`, Google/Kakao OAuth |
| Users | `GET me`, `PATCH me`, `PATCH me/password`, `DELETE me` |
| Entries | `GET` (with `from`/`to` query), `GET :id`, `POST`, `PATCH :id`, `DELETE :id` |
| Tags | `GET` (user's tag list) |
| Stats | `GET summary`, `GET trend`, `GET tags` (all accept period/date-range params) |

### Environment Variables

Required in `.env`: `PORT`, `NODE_ENV`, `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_DATABASE`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `FRONTEND_URL`. Social OAuth keys added when enabling Google/Kakao login.
