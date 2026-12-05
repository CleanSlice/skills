# CleanSlice Refactor Workflow

A refactor changes **where code lives and how it is shaped, never what it does**. Audit the slice against the canonical layout, write the move table into PLAN.md, move one slice at a time, prove nothing changed with `check` + typecheck + tests. Anything that would change behaviour, a Prisma schema or an API contract goes into PLAN.md under **Found, not done** and becomes a separate task.

Read the full MCP document first: `search("refactor")` → `00-quickstart/refactor.md`.

---

## Canonical API slice layout (the target)

```
api/src/slices/{group}/{slice}/
├── {slice}.prisma                    # if the slice owns a table
├── {slice}.module.ts                 # { provide: I{Slice}Gateway, useClass: {Slice}Gateway }
├── {slice}.controller.ts             # injects the service, or the abstract gateway for pass-through CRUD
├── index.ts                          # public contract of the slice
├── domain/
│   ├── index.ts
│   ├── {slice}.types.ts              # I{Slice}Data, ICreate{Slice}Data, {Name}Types, ID prefix
│   ├── {slice}.gateway.ts            # abstract class I{Slice}Gateway (DI token)
│   ├── {slice}.service.ts            # business rules (optional for pure CRUD)
│   └── {slice}.errors.ts             # extends BaseError
├── data/
│   ├── {slice}.gateway.ts            # FLAT — extends I{Slice}Gateway; Prisma and/or repositories + mapper
│   ├── {slice}.mapper.ts             # FLAT — sync toData / toCreate / toUpdate
│   └── repositories/                 # the ONLY subfolder of data/
│       └── {name}/                   # one folder per repository
│           ├── {name}.repository.ts  # {Name}Repository; imports SDK + @nestjs/common only
│           ├── {name}.types.ts       # its OWN types (I{Name}Response…)
│           └── {name}.loader.ts      # optional private helpers
└── dtos/
    ├── index.ts
    ├── {slice}.dto.ts
    ├── create{Slice}.dto.ts          # camelCase
    ├── update{Slice}.dto.ts
    └── filter{Slice}.dto.ts
```

Specs sit next to their subject or under `data/tests/`. File headers `// @scope / @slice / @layer / @type` must match the new location.

### `data/` smells → fix

| You find | Do |
|----------|----|
| `data/gateways/`, `data/mappers/` | Flatten: `data/{slice}.gateway.ts`, `data/{slice}.mapper.ts`; delete folders and barrels |
| Several `*.gateway.ts` in one `data/` | Split into slices, or one gateway over `repositories/*` (registry) |
| `data/{slice}.repository.ts` calling Prisma | Merge queries into the gateway, delete. Prisma IS the repository |
| `data/repositories/stripe.repository.ts` (flat) | `data/repositories/stripe/stripe.repository.ts` + `stripe.types.ts` |
| `data/driver/`, `data/clients/`, `data/adapters/` holding a wrapper | Move to `data/repositories/{name}/`; class `{Name}Repository` |
| Repository returns SDK types / `any` into the gateway → domain | Add `{name}.types.ts`; mapper converts to `I{Slice}Data` |
| Repository imports `../domain` or the mapper | Move domain-facing code into the gateway; repository keeps SDK calls + own types |
| Repository reads ConfigService / tenant / feature flags | Gateway passes plain arguments in |
| `data/index.ts` exporting the concrete gateway | Delete (keep only if another slice composes the mapper) |

### Other smells → fix

| Smell | Fix |
|-------|-----|
| `interface IUserGateway` | `abstract class IUserGateway`; concrete `extends` + `super()`; `provide: IUserGateway` |
| `StripeService`, `AiService` in domain | `StripeRepository` + mapping in the gateway + rule in the slice service |
| Controller injects `PrismaService` or anything from `data/` | Inject the service / abstract gateway |
| Service imports a concrete gateway, Prisma or an SDK | Depend on the abstract gateway |
| Business rule in gateway or mapper | Move to the service unchanged |
| Async mapper / DB call in mapper | Mapper is sync; the call goes to the gateway |
| `users/` slice folder, `create-user.dto.ts` | `user/`, `createUser.dto.ts` |
| `HttpException` thrown in domain | Domain error extending `BaseError` |
| Module exports the concrete gateway or a repository | Export the service (and the abstract gateway if needed) |

---

## Phases

**0. MCP search** — `refactor`, `slice structure`, `repository pattern`, `gateway pattern`, `nestjs standards`, `boundary check`. The slice you were asked to refactor is not evidence of the rule.

**1. Audit** — baseline first:
```bash
cd api && bun run check && bun run typecheck && bun run test
```
Then a file-by-file table: `path → what it actually is → canonical path → action`. Record the baseline numbers (violations, tests).

**2. Plan (PLAN.md)** — move table (from → to), new files, deletions, code moves (same logic, new home), import rewrites, module changes, order (lowest group first, one slice per commit), verification commands, **Found, not done**. An approved refactor task authorizes the moves; ask only if the plan changes scope.

**3. Execute** — in order, typecheck after each step: `git mv` + fix headers → repository folders + `{name}.types.ts`, strip domain imports → delete Prisma wrappers (paste queries into the gateway unchanged) → interface → abstract class → rules up to the service / I/O down to the gateway, unchanged → rewrite imports, drop dead barrels → module providers/exports → move specs, re-point imports only. A failing test means behaviour changed: fix the move, never the test.

Never while refactoring: rename routes/operationIds/DTO fields "while here", add validation/logging/null checks, touch `*.prisma` or migrations, reformat untouched files, delete a test because it stopped compiling.

**4. Verify & report**
```bash
cd api && bun run check && bun run typecheck && bun run test && bun run build
git diff --stat                               # only the slice
git diff -- '*.prisma' 'prisma/' 'dtos/'      # empty for a pure refactor
```
Report moved / deleted / new / code moves / checks (before → after) / not verified / found-not-done. A green `check` proves the three boundary rules only — the hand audit covers the rest.

Commit: `refactor(api/{slice}): <what moved>` — never mixed with `feat` or `fix`.

---

## Frontend

Same workflow for `app/slices/{slice}`: state in `stores/{slice}.ts`, `components/{name}/Provider.vue` as entry, generated SDK in `data/repositories/api/` untouched. See `frontend.md`.
