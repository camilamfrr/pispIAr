# AGENTS.md

PispIAr: an interactive operations manual with a RAG assistant. This file is the shared guide for AI agents; the README is the source for humans and wins if they disagree.

## Monorepo

pnpm workspace, Node >= 24.

```text
apps/
  api/       NestJS 12, Prisma 7 (Postgres + pgvector), Redis (ioredis), S3, Gemini via the AI SDK. Jest, oxlint.
  web/       Next 16.4, React 19.3, Tailwind 4. Vitest, Playwright.
  migrator/  One-off production job that runs `prisma migrate deploy` before the API starts (docker-compose.prod.yml).
docs/
  contracts/ agreements between pairs (API contracts, permissions)
  deploy/    deployment inventory, architecture and budget
specs/       one folder per feature (Spec-Driven Development)
DESIGN.md    design system for the web
```

Root scripts: `pnpm dev:api`, `pnpm dev:web`, `pnpm build`, `pnpm lint`, `pnpm test`.

## API (`apps/api`)

- One folder per domain module in `src/` (`auth`, `documents`, `chat`, `procedures`, `executions`, `areas`, `users`, ...).
- Unit tests (`*.spec.ts`) sit next to their source. Integration tests live in `apps/api/test`.
- `chat` uses ports and adapters: outside integrations go in `chat/adapters` (`prisma-*.ts`, `gemini-*.ts`).

## Web (`apps/web`)

- Read `apps/web/AGENTS.md` first: this Next version has breaking changes, so check `node_modules/next/dist/docs/` before writing code.
- `app/` holds the routes, with Spanish paths (`/documentos`, `/ejecuciones`, `/asistente`).
- `components/<domain>` and `lib/<domain>` mirror each other.
- Unit tests live in `apps/web/tests` (mirroring `app/`, `components/`, `lib/`); Playwright tests in `apps/web/e2e`.

## UI

- For any visual change, follow `DESIGN.md`. If `DESIGN.md` and the code disagree, the code wins: report it and fix the doc.
- Colors only through the tokens in `app/globals.css` (`bosque`, `texto-suave`, `borde`, ...). Never raw Tailwind colors or hex values.
- Reuse the classes in `components/documents/design.tsx` and `components/documents/list-design.tsx`.
- UI copy is in Spanish.

## Specs (SDD)

- Each feature has a folder `specs/NNN-feature-name/` with `spec.md` (what and why), `plan.md` (how) and `tasks.md` (steps and status). Specs are written in Spanish.
- Tasks are numbered `T01`, `T02`, ..., each with its planned commit message. Test first: write the test, see it fail, then make it pass.
- Do not create task documents in `odd/tasks/`; each feature is documented in `specs/`.

## Git

- `main` is the stable version and `develop` is the integration branch.
- Each task goes in a branch from `develop`: `feat/...`, `fix/...`, `docs/...`.
- To integrate a task, merge its branch into `develop` locally and push `develop` directly. There are no pull requests.
- Before pushing to develop, run `pnpm lint` and `pnpm test` locally; CI runs after the push, so a red CI on develop must be fixed right away.
- Conventional Commits, all in English: a type (`feat`, `fix`, `docs`, `test`, `refactor`, `style`, `chore`), an optional scope and an imperative description. Example: `feat(documents): add review reminders`.

## Tests

| What | Command |
|---|---|
| API unit | `pnpm --filter api test` |
| API integration | `pnpm --filter api test:e2e` |
| Web unit | `pnpm --filter web test` |
| Playwright, mocked API | `pnpm --filter web test:e2e` |
| Playwright, real API | `pnpm --filter web test:e2e:integracion` |
| Lint | `pnpm lint` |

> [!WARNING]
> Every run of `pnpm --filter api test:e2e` resets the `manual_test` database with `prisma migrate reset --force`. It only runs against a local database whose name ends in `_test`, needs Docker, and Prisma asks for the user's explicit consent when an agent launches it.

## Prisma migrations

Some database objects are hand-written in the migrations because Prisma cannot describe them, and a new generated migration may try to drop them.

1. Create the migration without applying it, from the repository root:
   `pnpm --filter api exec prisma migrate dev --create-only --name <name>`
2. Review the SQL in `apps/api/prisma/migrations/<timestamp>_<name>/migration.sql`.
3. Remove any `DROP INDEX`, `DROP EXTENSION`, `DROP TEXT SEARCH CONFIGURATION` or `DROP CONSTRAINT` for the protected objects below, unless it is an intended, approved change.
4. Check that the protected objects are kept:
   - `chunks_embedding_idx`: HNSW semantic search (pgvector). Hand-written in `add_chunks`.
   - `chunks_content_fts_idx`: Spanish full-text search. Hand-written in `add_chunks`.
   - `chunks_content_fts_es_unaccent_idx`: accent-insensitive full-text search, with the `unaccent` extension and the `es_unaccent` text search configuration (both protected too). Hand-written in `add_document_search`.
   - `document_versions_one_current_idx`: one `CURRENT` version per document. Declared in `schema.prisma` through the `partialIndexes` preview feature, and checked as well.
   - The three `CHECK` constraints of `document_conflict_alerts`: `..._occurrences_check`, `..._pair_order_check`, `..._resolution_check`. Hand-written in `add_document_conflict_alerts`.

   Verify with `pnpm --filter api test:e2e test/documents/indexes` (it resets `manual_test`).
5. Apply it and regenerate the client:
   `pnpm --filter api exec prisma migrate deploy`
   `pnpm --filter api exec prisma generate`

> [!WARNING]
> Never apply a migration with `prisma migrate dev`. Use it only with `--create-only`, and apply with `prisma migrate deploy`.
