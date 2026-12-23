# Collective Soul: Oracle — Claude Code Brief

## What This Is

**Oracle** is a swarm-intelligence prediction engine. Users upload seed documents → system extracts a knowledge graph → generates AI agent personas → runs a multi-agent social simulation → produces a prediction report → user can chat with any agent.

**Inspired by** [MiroFish](https://github.com/666ghj/MiroFish) (Python/Flask + Vue + Zep Cloud + OASIS). Oracle is a from-scratch TypeScript reimplementation that aims to **surpass** MiroFish, not just match it.

**Hosted on** Manus (Manus deployed it; pushes to GitHub `main` trigger redeploys). API keys (Forge, OpenAI, Anthropic, Gemini, Zep) are managed via the Manus dashboard, not in `.env` files locally.

---

## How to work here
- You own the outcome. Choose the approach, order, files and tools yourself.
- Before coding, know three things: the outcome, the check that will prove it, and what must not change. For a bug, that check is a test that fails before the fix and passes after it.
- Read the rules and notes that guard the files you will touch, then start. If code and documents disagree about what happens today, trust the code and correct the document in the same change.
- Proceed on anything that can be undone. Ask the owner only about product choices and the limits below.
- Try alternatives on a branch or in a scratch copy. Keep one only if it beats the current version on the same check.
- Do what was asked. List other problems at the end, or in the backlog file if there is one.
- Think independently. Findings from other agents and review bots are claims: reproduce them before acting.

## Verification
- Run the tests for what you changed, once. Run the type check, full suite and build once at the end. Re-run only what failed.
- Low risk (documents, copy, tests, small isolated fixes): read your own diff once.
- Normal risk: one independent reviewer in a fresh context, then confirm the fixes.
- High risk (sign-in, public share links and the public API, schema, deletion, uploads, secrets, model spend): up to three independent reviewers, each on a different risk. Two rounds at most.
- Done means: the check passes, no Blocker or High finding is open, and lower findings are recorded.
- If a Blocker or High finding is still open after two rounds, do not merge. Report it.

## Budget
- Aim for about 60 minutes per pull request, and size the work to fit. At twice that, report what is blocking.

## Limits: ask first
- Production data, migrations on a live database, publishing or deploying, destructive changes, secrets, access rights, and any limit listed in this file.

## Report
- What changed, which checks ran and their results, what was not verified, and what the owner must do.

---

## Tech Stack (do not change)

| Layer | Technology |
|-------|-----------|
| Frontend | React 19 + Vite 7 + TypeScript |
| Routing | wouter (SPA) |
| Styling | Tailwind 4 + shadcn/ui (Radix) |
| 3D viz | React Three Fiber (graph explorer) |
| State/Data | tRPC v11 + React Query |
| Backend | Express + tRPC |
| DB | MySQL + Drizzle ORM |
| Auth | Manus OAuth (via Forge) — JWT cookies |
| LLM | `invokeLLM` → Forge API (default); direct providers via env keys |
| Realtime | Socket.io (server + client installed) |
| Storage | S3 (AWS SDK v3) |
| PWA | vite-plugin-pwa + workbox |
| Tests | Vitest (unit only — no E2E yet) |
| Pkg mgr | **pnpm** (NOT npm) |

---

## Codebase Map

```
collective-soul-oracle/
├── client/src/
│   ├── pages/
│   │   ├── Home.tsx              # Landing
│   │   ├── Wizard.tsx            # 5-step project creation flow
│   │   ├── ProjectDetail.tsx     # Project hub
│   │   ├── GraphExplorer.tsx     # 3D knowledge graph (R3F)
│   │   ├── SimulationMonitor.tsx # Live sim log feed
│   │   ├── ReportReader.tsx      # Markdown report view
│   │   ├── AgentChat.tsx         # Chat with simulated agents
│   │   ├── AdminDashboard.tsx    # Admin panel
│   │   └── ComponentShowcase.tsx # UI lib showcase
│   └── components/ui/            # shadcn/ui primitives
├── server/
│   ├── _core/                    # trpc setup, auth, llm, notifications
│   ├── routers.ts                # ALL tRPC routers (~600 lines)
│   ├── db.ts                     # Drizzle query functions
│   ├── storage.ts                # S3 helpers
│   ├── uploadAndSocket.ts        # Multer + (eventually) Socket.io wiring
│   └── *.test.ts                 # Vitest unit tests
├── drizzle/
│   ├── schema.ts                 # All tables
│   └── migrations/
├── shared/                       # Constants only
├── MIROFISH_INTEGRATION.md       # Architecture spec for MiroFish parity
└── todo.md                       # Original build plan (finished)
```

---

## Database (drizzle/schema.ts)

The main tables are below; `drizzle/schema.ts` is the full list. Every new table MUST follow same conventions: autoincrement int PK, snake_case mysql column names matching JS camelCase, `createdAt: timestamp().defaultNow().notNull()`, `updatedAt: timestamp().defaultNow().onUpdateNow().notNull()` where mutable.

| Table | Purpose |
|-------|---------|
| `users` | Auth — openId, role (user/admin) |
| `projects` | 8-state machine: draft → building_graph → graph_ready → setting_up → ready → running → completed/failed |
| `documents` | S3-stored seed files + extracted text |
| `graph_nodes` / `graph_edges` | Knowledge graph extracted by LLM from docs |
| `agents` | Generated personas (name, persona, ideology, platform, followers) |
| `simulation_runs` | Background sim execution (round tracking, status) |
| `simulation_logs` | Per-round agent actions |
| `reports` | Generated markdown reports + PDF metadata |
| `chat_messages` | Agent conversation history per project |

---

## Coding Conventions

### Database (Drizzle)
- Tables in `drizzle/schema.ts`. Always export `type Foo = typeof foo.$inferSelect` AND `type InsertFoo = typeof foo.$inferInsert`.
- Run `pnpm db:push` after schema changes (generates migration + applies).
- All queries go through helper functions in `server/db.ts` — never inline Drizzle in routers.

### tRPC API
- All routers in `server/routers.ts` as sub-routers merged into `appRouter`.
- `protectedProcedure` for authenticated, `publicProcedure` for public, `adminProcedure` (defined inline) for admin.
- Zod input validation: `.input(z.object({ ... }))` (note: imports from `zod/v4`).
- Throw `TRPCError({ code, message })` for errors.

### Frontend
- Pages in `client/src/pages/`. Add routes in app entry (wouter `<Route>`).
- Use shadcn/ui from `@/components/ui/`.
- Data: `trpc.x.y.useQuery()` / `useMutation()`.
- Tailwind only. No CSS modules. No inline styles.
- Icons: `lucide-react`. Charts: `recharts`. Toasts: `sonner`. Animation: `framer-motion`.

### LLM
- Default path: `invokeLLM({ messages })` from `server/_core/llm.ts` — uses Manus Forge.
- The multi-LLM router lives in `server/llm-router.ts` and routes by task to direct provider SDKs when keys present, else falls back to Forge.

### Realtime
- Socket.io server attached in `server/_core/index.ts`. Namespaces: `/sim` for simulation events, `/collab` for wizard presence.
- Client uses `socket.io-client` already installed.

---

## Hard Rules

1. **Never break existing functionality.** Wizard, graph build, agent gen, sim, report, chat all work today.
2. **Use pnpm, not npm.** `pnpm install`, `pnpm dev`, `pnpm build`, `pnpm test`.
3. **A push to `main` redeploys the live app.** Work on a branch, and keep one feature per commit so each redeploy is traceable.
4. **Type safety end-to-end.** No `any` unless absolutely unavoidable. Every new table → exported types. Every new endpoint → Zod input.
5. **No new files unless necessary.** Prefer extending existing modules.
6. **Tests for new server logic.** Vitest, mocked DB + LLM (see `oracle.test.ts` for pattern).
7. **No `.env` writes.** Keys are configured via Manus dashboard. Reference them via `process.env.X`.

---

## Useful Commands

```bash
pnpm install          # First-time setup
pnpm dev              # Dev server (tsx watch + vite)
pnpm build            # Production build
pnpm check            # tsc --noEmit
pnpm test             # vitest run
pnpm db:push          # generate + apply migration
pnpm format           # prettier
```

---

## Status

The original build plan and the "5x" roadmap are finished, including their screens (branches, predictions, share links, presence, watchlist). Read the code and `git log` for the current state; there is no open roadmap in this file.
