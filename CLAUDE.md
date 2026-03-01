# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup          # Install deps, generate Prisma client, run migrations
npm run dev            # Start dev server (Turbopack) at localhost:3000
npm run build          # Production build
npm run lint           # ESLint (Next.js preset)
npm test               # Run all tests with Vitest
npx vitest run src/lib/__tests__/file-system.test.ts  # Run a single test file
npm run db:reset       # Reset database (destructive)
```

## Architecture

UIGen is an AI-powered React component generator. Users describe components in a chat interface, Claude generates code via tool calls, and a live preview renders the result — all without writing to disk.

**Stack:** Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, Prisma/SQLite, Vercel AI SDK with Anthropic Claude.

### Core Flow

1. User sends message → `ChatContext` (useChat from Vercel AI SDK) → `POST /api/chat/route.ts`
2. Route calls `streamText()` with Claude and two tools: `str_replace_editor` (create/edit/view files) and `file_manager` (rename/delete)
3. Tool calls modify the in-memory `VirtualFileSystem` → `FileSystemContext` updates UI
4. `PreviewFrame` renders generated code in an iframe using Babel Standalone for JSX transpilation

### Key Modules

- **`src/lib/file-system.ts`** — `VirtualFileSystem` class: in-memory FS with create/read/update/delete, serializes to JSON for database persistence
- **`src/lib/contexts/chat-context.tsx`** — Chat state provider wrapping Vercel AI SDK's `useChat`
- **`src/lib/contexts/file-system-context.tsx`** — FS state provider; processes AI tool call results to update the virtual file system
- **`src/lib/tools/str-replace.ts`** — Defines the `str_replace_editor` tool schema used by the AI
- **`src/lib/tools/file-manager.ts`** — Defines the `file_manager` tool schema used by the AI
- **`src/lib/provider.ts`** — Model provider; returns real Claude model or `MockLanguageModel` when no API key is set
- **`src/lib/auth.ts`** — JWT auth using jose; sessions stored in httpOnly cookies
- **`src/lib/prompts/generation.tsx`** — System prompt for component generation
- **`src/app/main-content.tsx`** — Main layout: resizable split panels (Chat | Preview/Code)

### Path Alias

`@/*` maps to `./src/*` (configured in tsconfig.json).

### Auth Model

Authentication is optional. Anonymous users can generate components; registered users get project persistence via Prisma/SQLite. Server actions in `src/actions/` handle signUp/signIn/signOut and project CRUD.

## Code Style

Comment abundantly. All functions, non-trivial logic, and important decisions should have explanatory comments.

### Environment

- `ANTHROPIC_API_KEY` — Optional. Without it, a mock provider returns static responses.
- `node-compat.cjs` — Required polyfill loaded via `NODE_OPTIONS` for Babel Standalone compatibility.
