# frontend/ — lychee webapp

Vue 3 SPA for lychee, a self-hosted manga/comic/ebook media server. See the
[repo-root AGENTS.md](../AGENTS.md) for the monorepo overview; this file covers
`frontend/` specifically.

## Stack

- **Framework:** Vue 3.5, Composition API, `<script setup lang="ts">` everywhere —
  no Options API, no runtime `defineComponent` prop declarations (use
  `defineProps<{...}>()` + `withDefaults`).
- **Language:** TypeScript, `strict: true`, `noUnusedLocals`/`noUnusedParameters`
  on (see `tsconfig.json`) — unused symbols are a build error, not a lint warning.
- **Build/dev:** Vite+ 1.10 (Vite 8.4 / Rolldown), with **Bun 1.4.5** as package
  manager/runner (`bun install`, `bun run <script>`, `bunx`). Node 24 LTS runs
  the tooling; Vite+ requires `^22.18.0 || ^24.11.0 || >=26.0.0`. A global
  `vp` installation is optional: package scripts use the installed local CLI.
- **Styling:** Tailwind CSS v4 (CSS-first config, no `tailwind.config.js` — see
  `src/style.css`) + DaisyUI 5.
- **State:** Pinia (setup-store syntax — `defineStore(id, () => {...})`, not the
  options-object form).
- **Routing:** Vue Router.
- **API client:** `openapi-fetch`, typed from a generated OpenAPI schema.
- **Testing:** Vitest + `@vue/test-utils`, `happy-dom` environment.
- **Lint/format:** Oxlint and Oxfmt through Vite+ (`bun run lint`, `bun run
  fmt`). `bun run check` checks formatting, lints, then runs `vue-tsc`. Generated
  API types and the MSW worker are excluded from formatting.
- **Native TypeScript:** `typescript` is an exact alias to
  `typescript-native-bridge@6.0.3-bridge.19.tsgo.7.0.2`, matching Bannered Mare.
  It preserves the TypeScript 6.0.3 compiler API for Vue tooling while running
  TypeScript 7.0.2's native checker. `vue-tsc` must print `TNB ACTIVE`. Keep the
  alias pinned and retain `vue-tsc`: stock TypeScript 7 cannot check Vue SFCs.
  The bridge supports glibc Linux, macOS, and Windows; Alpine/musl is unsupported.
  Vite+'s standalone type-check is disabled because it cannot resolve SFC props;
  type-aware lint stays enabled. Do not add a blanket `*.vue` module shim.
- **No path aliases** — imports are relative (`../types`, `./client`), not `@/…`.

## Layout

```
src/
  api/         # typed backend client + generated schema + SSE + read-query mappers
  components/  # reusable UI pieces (PascalCase .vue)
  layouts/     # AppShell (the persistent nav/chrome around routed views)
  views/       # one component per route; views/settings/ for the Settings sub-panels
  stores/      # Pinia stores
  lib/         # framework-free helpers (formatting, sorting, theme registry, toasts…)
  router/      # route table
  types/       # hand-authored UI-facing domain types
```

Routing (`router/index.ts`): most routes nest under `AppShell` (the persistent
chrome); the reader (`/read/:id`) is deliberately **outside** the shell — it's
full-screen and owns its own layout.

## The API layer — read this before touching data fetching

`src/api/schema.d.ts` is **generated, not hand-edited** — it's
`openapi-typescript` run against `backend/openapi.json`. After any backend
router/schema change:

```sh
# from repo root
just api-gen
# equivalent, run separately:
#   (backend)  uv run python scripts/dump_openapi.py
#   (frontend) bun run api:gen
```

Do this in the same change as the API-affecting edit — `bun run build` runs
`vue-tsc --noEmit` first and will fail on drift between the client and the
schema.

Three layers, don't collapse them:

- **`api/client.ts`** — the raw typed client (`export const api =
  createClient<paths>()`) plus narrowed type aliases pulled from
  `components["schemas"]`. Requests are same-origin; Vite's dev server proxies
  `/api` → `http://127.0.0.1:8000` (see `vite.config.ts`).
- **`api/queries.ts`** — functions that call `api.GET/POST/…` and map the raw
  API response shape to the UI-facing types in `types/`. This is also where API
  error bodies (`{"error": {"code", "message"}}` — see backend `AGENTS.md`) get
  turned into thrown `Error`s components can catch.
- **`types/index.ts`** — hand-authored UI domain types. Some still predate the
  generated client (a comment there says as much); prefer deriving new types
  from the generated `schema.d.ts` over hand-writing new duplicates.

**Live updates** go over SSE, not polling: `api/events.ts` owns one shared
`EventSource` (`connectTaskStream()`, called once at app start) and exposes
`activeTasks`, `onTaskDone`, `onTaskEvent` for views to react to scan/download
progress without each opening their own connection.

## Mock harness (`src/mocks/`) — run the UI without a backend

`bun run dev:mock` (or `just fe-mock`) serves the SPA against
[MSW](https://mswjs.io/) instead of a real FastAPI backend — no `uv run` / `just
be-dev` / database required. Set `VITE_USE_MOCKS=true` and Vite's `/api` proxy
disables itself (`vite.config.ts`) in favor of `public/mockServiceWorker.js`
intercepting `fetch`/`EventSource` in the browser.

- **`mocks/handlers.ts`** — one `http.get/post/…` handler per real endpoint
  (series, chapters, dashboard, taxonomy, libraries, providers/trackers,
  downloads, import, fs browser, `/api/events` SSE). Mutating endpoints edit
  the in-memory fixtures in place, so create/update/delete/favorite/progress
  all persist for the rest of the dev session (until a full reload).
- **`mocks/data/*.ts`** — the fixtures themselves: `series.ts` has ~20
  hand-authored "flagship" series plus a seeded-random long tail (~120 total
  across manga/comics/galleries) so grids, search, filters, and pagination
  have something real to chew on; `chapters.ts` derives per-series chapter
  rows (volumes, read state, in-flight download demos) from those series;
  the rest cover libraries, collections, providers/trackers, downloads, and
  the smaller settings panels (about/import/sync/fs).
- **`mocks/taskBus.ts`** — simulates the backend's task queue: `simulateTask()`
  fires `started → progress → done|failed` on a timer, and every `/api/events`
  connection forwards those events, so scan/sync/match/download/taxonomy-refresh
  drive real progress bars and toasts instead of resolving instantly.
- **`mocks/images.ts`** — generates placeholder cover/page/gallery art as
  seeded SVG (no binary fixtures, no external image host — everything renders
  offline and stays stable across reloads).
- **`mocks/utils.ts`** — seeded RNG + date/id/cursor helpers shared by the
  fixtures, so the mock library looks the same on every reload instead of
  reshuffling.

This is dev/demo tooling only — it's not wired into `bun run test` (existing
smaller unit tests mock `api/client.ts` directly with `vi.mock`; HTTP contract
tests use test-owned MSW handlers). Regenerate nothing here after an `api:gen` — the mocks are hand-typed
against `components["schemas"]`, so a backend contract change surfaces as a
type error in `mocks/` the same way it would anywhere else.

## Styling conventions

- **Use DaisyUI component classes and canonical Tailwind utilities** (`shrink-0`,
  `grow`) — not deprecated aliases (`flex-shrink-0`) and not raw arbitrary
  values (`aspect-[2/3]`, hex colors in `class=`) unless there's genuinely no
  token for it. If you need a repeated one-off value, add a named utility/class
  in `src/style.css` (see `.cover`, `.segmented`, `surface-border` there) rather
  than sprinkling the same arbitrary value across templates.
- Theming is a full DaisyUI theme swap (`data-theme` on `<html>`), not per-component
  dark-mode classes — themes are defined in `style.css` (`@plugin "daisyui/theme"`
  blocks) and registered in `lib/theme.ts`. Every theme has a light/dark
  "pair"; if you add a theme, add its pair too.
- Shared design tokens (border color, corner radius) live as CSS custom
  properties at the top of `style.css` (`--surface-border`, `--radius-*`) —
  reuse them instead of hardcoding a new border/radius value.
- Tailwind's class scanner purges classes it can't see in templates; if a class
  is only ever assembled from a TS string map (status colors, badge variants),
  it must be force-included via `@source inline(...)` in `style.css` (see the
  existing examples) or it will silently vanish from the production build.

## Commands

Run from `frontend/` (or via the root `justfile`):

```sh
bun install                 # install deps
bun run dev --port 5173     # dev server (proxies /api → :8000)
bun run dev:mock            # dev server against MSW-mocked data — no backend needed
bun run fmt                 # format frontend sources/config/docs
bun run check               # format-check + lint + Vue type-check
bun run typecheck           # vue-tsc --noEmit (native bridge)
bun run test                # vp test run (quick iteration)
bun run test:coverage       # whole-app coverage + enforced floors
bun run build               # vue-tsc --noEmit && vp build (typecheck is part of build)
bun run preview             # serve the production build
bun run api:gen             # regenerate src/api/schema.d.ts from ../backend/openapi.json
```

**Full CI gate** (`just fe-check`): `bun run check && bun run test:coverage && bun
run build`. Run this before considering
frontend work done. A `Stop` hook already blocks on outstanding `vue-tsc`
errors, but tests are not hooked, so run them explicitly. For UI-visible
changes, also start `bun run dev` and check the change in a browser — type
checks and unit tests don't verify visual/interaction correctness.

## Testing

- Test files are colocated `*.test.ts` next to what they test (e.g.
  `components/ErrorState.test.ts`, `api/queries.test.ts`, `lib/description.test.ts`),
  picked up by Vitest's `include: ["src/**/*.test.ts"]`.
  There is no separate `__tests__/` tree.
- Component tests use `@vue/test-utils`'s `mount()` and assert on rendered
  text/emitted events, not internals — see `components/ErrorState.test.ts`.
- `happy-dom` is the test DOM environment (not `jsdom`).
- `src/test/setup.ts` auto-unmounts wrappers and clears DOM/storage; Vitest
  restores spies and stubbed globals. Attach wrappers to `document.body` for
  focus/visibility assertions. Use fake timers and controlled promises for races.
- `api/transport.test.ts` uses real openapi-fetch requests with test-owned MSW
  handlers (`onUnhandledFrame: "error"` in MSW 3). Existing smaller unit tests
  still mock `api/client.ts`; the dev harness is not shared test data.
- Coverage includes all product `.ts`/`.vue` files, including unimported screens.
  Only tests/helpers, generated/type declarations, mock fixtures, and `main.ts`
  are excluded. Keep that denominator; do not exclude difficult product code.
- Global floors match TBM: **85% lines, statements, functions, and branches**,
  including every product screen. Stronger per-file gates protect core API/state,
  detail screens, authentication, imports, downloads, and taxonomy editing. See
  [the testing review](../notes/testing.md) for measured results and remaining gaps.
- `src/test/appApi.ts` provides a fresh typed, test-owned HTTP dataset per test,
  request recording, fail-once responses, and task events. It never imports the
  dev mock database. `src/test/views.ts` mounts real screens with Pinia/memory
  routing; `observers.ts` controls intersection/resize signals; `player.ts` is a
  media-player boundary fake. Use component public interfaces and visible UI,
  not setup internals, when exercising workflows.

## Component conventions

- Props: `defineProps<{...}>()` with `withDefaults` for defaults, not runtime
  prop objects. Document non-obvious props with a `/** ... */` comment above
  the field (see `CoverImage.vue`).
- Prefer composables/plain functions in `lib/` over component-to-component
  coupling for cross-cutting concerns (toasts: `lib/toast.ts`, theme:
  `lib/theme.ts`, sorting/formatting: `lib/sort.ts`/`lib/description.ts`).
- Route transitions, shimmer/skeleton states, and other "polish" details are
  usually already solved somewhere in `style.css` or an existing component —
  check before adding a new one-off animation.

## Dependency maintenance

See [the dependency review](../notes/dependency-modernization.md) for the
Bannered Mare comparison, version coupling, verification, and deferred work.
Keep `vite-plus`, its `vite` alias, and the `vite` override on the same exact
release. Tests import from `vite-plus/test`; configuration imports from
`vite-plus`. Preserve the separate test config to avoid loading Tailwind in tests.

## Architecture reference

Design rationale for the frontend stack choice is
[ADR 03](../notes/decisions/03-frontend-stack.md); the reader's requirements
(paging, prefetch, fit modes, progress tracking) are covered in
[ADR 11](../notes/decisions/11-reading-progress.md) and
[ADR 09](../notes/decisions/09-image-serving.md) (image/page serving the
reader consumes). The full ADR index is
[`../notes/decisions/`](../notes/decisions/).
