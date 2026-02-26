# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup       # First-time setup: install deps + generate Prisma client + run migrations
npm run dev         # Start dev server with Turbopack on localhost:3000
npm run build       # Production build
npm run lint        # ESLint
npm run test        # Vitest test suite
npm run db:reset    # Force-reset the SQLite database and re-run migrations
```

Environment: add `ANTHROPIC_API_KEY` to `.env` — without it the app falls back to a `MockLanguageModel` that generates static demo components.

Path alias: `@/*` → `./src/*`

## Architecture

UIGen is a Next.js 15 (App Router) app where users describe React components in chat and Claude generates them live in a sandboxed preview. There are no real files written to disk — everything lives in an in-memory virtual file system that is serialized to SQLite for authenticated users.

### Data flow

1. User sends a message → `POST /api/chat` (`src/app/api/chat/route.ts`)
2. Server streams a `streamText` response from Claude (`claude-haiku-4-5`) using the Vercel AI SDK
3. Claude calls tools (`str_replace_editor`, `file_manager`) to create/edit files in a `VirtualFileSystem` instance reconstructed from the request body
4. On finish, the serialized file system and full message history are persisted to the `Project` table (authenticated users only)
5. The client's `FileSystemProvider` receives updated file nodes via the stream and triggers a preview refresh
6. The preview iframe (`PreviewFrame`) transpiles JSX to runnable code using Babel Standalone + importmaps, then executes it in a sandboxed iframe

### Key files

| File | Role |
|------|------|
| `src/lib/file-system.ts` | `VirtualFileSystem` class — all file operations, serialize/deserialize |
| `src/app/api/chat/route.ts` | Streaming AI endpoint; reconstructs VFS, calls Claude, persists on finish |
| `src/lib/provider.ts` | `getLanguageModel()` — returns real Anthropic model or `MockLanguageModel` |
| `src/lib/prompts/generation.tsx` | System prompt for component generation |
| `src/lib/tools/str-replace.ts` | `str_replace_editor` tool (view, create, str_replace, insert commands) |
| `src/lib/tools/file-manager.ts` | `file_manager` tool (create/delete files and directories) |
| `src/lib/transform/jsx-transformer.ts` | Transforms VFS files into an HTML page with importmap + Babel for iframe |
| `src/components/preview/PreviewFrame.tsx` | Sandboxed iframe that re-renders on file system changes |
| `src/lib/contexts/file-system-context.tsx` | React context managing VFS state client-side |
| `src/lib/contexts/chat-context.tsx` | React context wiring Vercel AI SDK `useChat` hook |
| `src/lib/auth.ts` | JWT session management via `jose` + Next.js cookies |
| `src/actions/index.ts` | Server actions: `signUp`, `signIn`, `signOut`, `getUser` |
| `prisma/schema.prisma` | Two models: `User` (email/password) and `Project` (messages + VFS data as JSON strings) |

### State management

- **Server state** (auth, projects): Next.js server actions (`"use server"`) + Prisma + SQLite
- **File system state**: `FileSystemProvider` holds the canonical `VirtualFileSystem`; refresh is triggered by a counter that `PreviewFrame` watches
- **Chat state**: `ChatProvider` wraps `useChat` from the Vercel AI SDK; messages include serialized file nodes sent to the API on each turn

### Preview sandbox

`PreviewFrame` generates an HTML document containing:
- An importmap that maps `@/components/*` paths to Blob URLs of each virtual file's content
- Babel Standalone for in-browser JSX transpilation
- React 19 loaded from CDN
- The entry point is always `/App.jsx` (or `/App.tsx`) in the virtual file system

### Authentication

Cookie-based JWT sessions (`jose`). Passwords hashed with `bcrypt`. Anonymous users can still generate components; projects are only persisted when logged in. `src/lib/anon-work-tracker.ts` tracks anonymous usage locally.

### Mock provider

`MockLanguageModel` in `src/lib/provider.ts` implements `LanguageModelV1` and simulates multi-step tool calls to generate Counter/Form/Card demo components. It is activated automatically when `ANTHROPIC_API_KEY` is absent and is limited to 4 `maxSteps` (vs. 40 for real Claude).
