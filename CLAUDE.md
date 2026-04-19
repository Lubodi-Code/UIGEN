# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup       # First-time setup: install deps, generate Prisma client, run migrations
npm run dev         # Start dev server on port 3000 (Turbopack)
npm run build       # Production build
npm run lint        # ESLint check
npm run test        # Run Vitest tests
npm run db:reset    # Reset SQLite database
```

Run a single test file: `npx vitest run src/lib/__tests__/file-system.test.ts`

## Environment

Requires `ANTHROPIC_API_KEY` in `.env` for Claude AI integration.

## Architecture

**UIGen** is a Next.js 15 (App Router) app that uses Claude AI to generate React components from natural language, with a live preview panel and virtual file system.

### Request Flow

1. User sends a message in `ChatInterface` → `POST /api/chat`
2. `src/app/api/chat/route.ts` calls Claude with tools (`str_replace_editor`, `file_manager`)
3. Claude's tool calls mutate the in-memory virtual filesystem (`FileSystemContext`)
4. `PreviewFrame` re-renders the JSX using Babel standalone (client-side transpilation)
5. Projects optionally persisted to SQLite via Prisma for authenticated users

### Key Directories

- `src/app/` — Next.js pages and API routes; `[projectId]/page.tsx` is the main workspace
- `src/app/api/chat/route.ts` — Streaming Claude AI endpoint with tool integration
- `src/lib/` — Core logic: `auth.ts` (JWT sessions), `file-system.ts` (virtual FS), `provider.ts` (model selection), `prompts/` (Claude system prompts), `tools/` (Claude tool definitions), `transform/` (JSX transformer)
- `src/actions/` — Next.js server actions for project CRUD
- `src/components/chat/` — Chat UI; `src/components/editor/` — Monaco editor + file tree; `src/components/preview/` — JSX preview renderer
- `src/lib/contexts/` — `ChatContext` and `FileSystemContext` manage shared client state

### Virtual File System

The file system (`src/lib/file-system.ts`) is entirely in-memory — no disk writes occur. Files are stored as a flat map of path → content. `FileSystemContext` wraps this and notifies React components on changes.

### Authentication

JWT sessions via JOSE library stored in HTTP-only cookies (7-day expiry). `src/middleware.ts` protects API routes. Projects work without authentication; `userId` on the `Project` model is optional.

### Database

SQLite via Prisma. Always read [prisma/schema.prisma](prisma/schema.prisma) before any work involving the database structure — it is the source of truth for models and relations.

Key points from the schema:
- `User`: `id` (cuid), `email` (unique), `password` (bcrypt), timestamps
- `Project`: `id` (cuid), `name`, `userId?` (nullable — anonymous projects allowed), `messages` (JSON string, default `"[]"`), `data` (JSON string, default `"{}"`), timestamps; cascades delete from User
- Generated Prisma client outputs to `src/generated/prisma`

Run `npm run db:reset` to wipe and re-migrate during development.

### Testing

Tests live in `__tests__/` directories alongside the code they test. Uses Vitest + React Testing Library with jsdom environment (`vitest.config.mts`).
