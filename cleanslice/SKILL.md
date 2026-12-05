---
name: cleanslice
description: CleanSlice architecture for NestJS + Nuxt full-stack apps. Use for vertical slice features, gateway pattern, Provider.vue, Pinia stores, DTOs, or any CleanSlice project work.
---

# CleanSlice

---

## Quick Start

CleanSlice organizes code into **vertical slices** — self-contained feature modules following Clean Architecture.

**Fixed stack:** NestJS + Prisma (API) · Nuxt 3 + Vue 3 + Pinia (App) · Tailwind + shadcn-vue (UI)

---

## Quick Reference

| Need | Answer |
|------|--------|
| Slice folder name | SINGULAR: `user/` not `users/` |
| Route/page files | PLURAL: `/users`, `users.vue` |
| DTO file name | camelCase: `createUser.dto.ts` |
| Data access layer | Gateway for database access; Repository for independent adapters |
| `data/` layout | Flat `{slice}.gateway.ts` + `{slice}.mapper.ts`; one subfolder `repositories/{name}/` with `{name}.repository.ts` + `{name}.types.ts` |
| Refactor request | `references/refactor.md`: audit table → PLAN.md move table → one slice per commit → `check` + typecheck + tests; no behaviour change |
| State management | Pinia `stores/` (NOT composables) |
| Component entry | `Provider.vue` required in every folder |
| DI tokens | Abstract class with `I` prefix: `IUserGateway` |
| Primary IDs | `<prefix>-<adjective>-<noun>-<12 Crockford>`; gateway mints with `formatId(prefix)` inside `withIdRetry`; validate with `@IsEntityId(prefix)` / `EntityIdPipe`; never `@default(uuid())`/`cuid()` |
| Backend order | schema → types → gateway → service → mapper → dtos → controller → module |
| Frontend order | nuxt.config → stores → components → pages |
| Implementation order | API first, then App |

---

## Bundled Resources

**References** (`references/`):

- `workflow.md` — authorized workflow, fix-bug workflow, git commits
- `backend.md` — NestJS slice structure, module, controller, service, gateway, mapper, DTOs, types
- `frontend.md` — Nuxt slice structure, auto-imports, Provider.vue, stores, composables
- `gateway.md` — Gateway pattern with full code examples (abstract class, DI wiring)
- `typescript.md` — TypeScript standards (no-any, I prefix, Types suffix, import aliases)
- `errors.md` — Error pattern (BaseError, domain errors, interceptor, no try/catch in controllers)
- `reliability.md` — Map to the MCP architecture documents: transactions, reliable external operations, authorization context, migrations and evidence
- `refactor.md` — Refactor workflow: canonical slice layout, `data/` smells → fixes, audit / plan / execute / verify, what a refactor must not touch

---

## When to Load References

1. **Load `references/workflow.md` when:**
   - Starting any new feature, project, or bug fix
   - User asks how to plan or structure work
   - Need the stage-by-stage workflow or the commit format
   - **Trigger phrases:** "new feature", "add", "create", "build", "implement", "plan", "start"

2. **Load `references/backend.md` when:**
   - Implementing any API slice (NestJS)
   - Writing controllers, gateways, mappers, DTOs, modules
   - Questions about backend file structure or standards
   - **Trigger phrases:** "controller", "DTO", "module", "NestJS", "API", "endpoint", "Prisma", "id", "primary key", "uuid"

3. **Load `references/frontend.md` when:**
   - Implementing any App slice (Nuxt)
   - Writing stores, components, pages, composables
   - Questions about auto-imports, Provider.vue, or Pinia
   - **Trigger phrases:** "store", "page", "component", "Nuxt", "Vue", "Provider", "frontend"

4. **Load `references/gateway.md` when:**
   - Implementing data access layer
   - Questions about Gateway vs Repository
   - DI injection tokens and abstract class pattern
   - **Trigger phrases:** "gateway", "repository", "data layer", "inject", "DI"

5. **Load `references/typescript.md` when:**
   - Questions about naming conventions or TypeScript rules
   - Writing interfaces, enums, types, or imports
   - Any code review or standards check
   - **Trigger phrases:** "interface", "enum", "type", "naming", "any", "import alias", "standards"

6. **Load `references/errors.md` when:**
   - Implementing error handling in any slice
   - Creating domain error classes
   - Questions about where errors belong or how they flow
   - **Trigger phrases:** "error", "exception", "throw", "not found", "catch", "BaseError"

7. **Load `references/refactor.md` when:**
   - Asked to refactor, restructure, reorganize or clean up an existing slice or the whole API/App
   - A slice's `data/` has `gateways/`, `mappers/`, a flat `*.repository.ts`, or a repository over Prisma
   - Reviewing whether existing code matches the canonical layout
   - **Trigger phrases:** "refactor", "restructure", "reorganize", "clean up", "move to", "bring to standard", "audit", "data folder", "repositories folder"

---

## Critical Rules

### Authorized workflow

Follow understand → plan → implement → verify. An approved task authorizes its scope; do not ask again between phases. Ask for missing blocking requirements or material scope changes. Preserve project merge/deploy gates. See `references/workflow.md`.

### Technology Stack (FIXED — Never Ask)

```
api/    → NestJS + Prisma
app/    → Nuxt 3 + Vue 3 + Pinia
styling → Tailwind + shadcn-vue
db      → PostgreSQL; persistence tests use the target database engine
```

### Slice Structure

```
API slice                           App slice
api/src/slices/{slice}/             app/slices/{slice}/
├── {slice}.module.ts               ├── nuxt.config.ts
├── {slice}.controller.ts           ├── pages/
├── domain/                         │   ├── {slices}.vue        ← plural
│   ├── {slice}.types.ts            │   └── {slices}/[id].vue
│   ├── {slice}.service.ts          ← optional, for business logic
│   └── {slice}.gateway.ts          ├── components/
├── data/                           │   └── {slice}/
│   ├── {slice}.gateway.ts          │       ├── Provider.vue    ← REQUIRED
│   ├── {slice}.mapper.ts           │       └── Layout.vue
│   └── repositories/{name}/        ├── stores/
│       ├── {name}.repository.ts    │   └── {slice}.ts
│       └── {name}.types.ts         └── composables/
└── dtos/
    ├── {slice}.dto.ts
    └── create{Slice}.dto.ts
```

`data/` is flat for the slice's gateway and mapper and has exactly one subfolder, `repositories/`, with one folder per repository. No `data/gateways/`, no `data/mappers/`, no flat `data/repositories/x.repository.ts`.

---

## Forbidden Patterns

| Wrong | Correct |
|-------|---------|
| Extra repository layer over Prisma | Gateway uses Prisma directly; independent adapters/capabilities may be repositories |
| Domain directly imports an external SDK | Domain gateway contract → data gateway → independent SDK adapter |
| `UserRepository` | `UserGateway` (Prisma IS the repository) |
| `data/gateways/`, `data/mappers/` | `data/{slice}.gateway.ts`, `data/{slice}.mapper.ts` (flat) |
| `data/repositories/stripe.repository.ts` | `data/repositories/stripe/stripe.repository.ts` + `stripe.types.ts` |
| Repository importing `domain/` | Repository keeps SDK calls + own types; the gateway adapts to domain |
| `@default(uuid())`, `cuid()`, `uuid()` for a primary key | `id String @id`; gateway: `formatId(USER_ID_PREFIX)` in `withIdRetry` |
| `composables/useChat.ts` for state | `stores/chat.ts` |
| `create-message.dto.ts` | `createMessage.dto.ts` |
| `ChatWindow.vue` | `chat/Provider.vue` |
| `features/` | `slices/` |
| `hooks/` | `stores/` |
| React / Next.js / Vite | Nuxt |
| Express | NestJS |
| TypeORM | Prisma |
| Vanilla CSS | Tailwind + shadcn-vue |
| File paths in Phase 1 | Save for Phase 2 |

---

## Git Commit Format

```
<type>: <description>
```

| Type | Description |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `docs` | Documentation only |
| `refactor` | Code change, no feature/fix |
| `test` | Adding/updating tests |
| `chore` | Maintenance tasks |

Add `!` for breaking changes: `feat!: change response format`

Rules: lowercase · no period · imperative mood · under 72 chars

---

## Official Documentation

- CleanSlice Docs: https://cleanslice.org
- CleanSlice MCP: https://mcp.cleanslice.org
- GitHub: https://github.com/CleanSlice/nest-nuxt-starter-kit

## Reliability and authorization references

Load `references/reliability.md` for transactions, provisioning, billing, retries, account linking, tenant isolation or migrations. Read the full MCP document named there before choosing an implementation. A successful build does not prove provider interoperability or release readiness.
