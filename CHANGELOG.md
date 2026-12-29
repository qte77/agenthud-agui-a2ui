# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- `.github/dependabot.yml`: version updates once a month instead of once a week, and one npm PR for `ui/` and `worker/`
  together instead of one per folder
- `AGENTS.md` is the only agent instruction file: the `CLAUDE.md` file that imported it is removed. Claude Code
  loads `AGENTS.md` by itself from 2.1.277 on, and from 2.1.281 on in sessions with telemetry off

### Removed

- `AGENT_REQUESTS.md`: escalation now goes through GitHub Issues, as the escalation
  table in qte77/qte77's `AGENTS.md` describes

### Security

- `shared/package.json` overrides: `vite` 8.2.4 -> 8.2.6 for the critical advisory GHSA-p4f5-76q4-ffq7
  (Dependabot alert #137). Vite is dev-only here, pulled in by `vitest`.

## [0.6.0] - 2026-12-14

### Added

- `ui/index.html`, `ui/public/index.md`: **agent-readiness quick wins for the page itself** (#276).
  The `<head>` now declares a markdown twin (`<link rel="alternate" type="text/markdown">`, pointing
  at the new `index.md`) and schema.org JSON-LD with a `WebSite` and a `SoftwareApplication` node.
  They target the `markdown-twins` and `schema-type-breadth` findings for this property (confirmed on
  the next scan). The
  origin-root items (`/.well-known/*`, `/auth.md`, `/developers`) belong in `qte77.github.io` and are
  not part of this change.

- `worker/src/a2a/handler.ts`: **A2A protocol v1.0.0** (#278). `POST /a2a` answers the v1.0
  `SendMessage` method: the result is `{"task": …}`, with no `kind` fields, `ROLE_AGENT`, and
  `TASK_STATE_COMPLETED` / `TASK_STATE_FAILED`. The v0.3 `message/send` method still answers in its old
  shape, pinned by a golden test, and now also reads text parts without `kind`. `A2A-Version` (header
  or query parameter) is checked: missing or empty means 0.3, `0.3` and `1.0` are served, and any other
  value gets `-32009` VersionNotSupportedError. The agent routes' CORS preflight now allows the
  `A2A-Version` and `A2A-Extensions` request headers.

- `worker/src/trial/`, `worker/src/agent/trial.ts`, `worker/src/worker.ts`: **trial tier — try 2-3
  real (non-`:free`) model renders with no key** (US-13). `POST /agent/trial-render` spends the
  owner's held OpenRouter key, hard-capped per visitor via a new `TrialQuotaDO` Durable Object
  (first DO usage in this repo — a sliding-window `RateLimit` binding can't express "3 uses, ever";
  KV's eventual consistency made it unsuitable too, both verified against current Cloudflare docs —
  see [ADR-0006](docs/decisions/0006-trial-key-quota.md)), plus a shared daily circuit-breaker.
  Turnstile-gated exactly like the existing keyless tier, checked before either quota to prevent a
  no-token requester from exhausting the shared daily cap for free. A failed render is refunded
  (doesn't cost the visitor a use) and returns an honest error rather than a stub. Browser side:
  `ui/src/agent/{trialRender,useTrialRender}.ts`, wired into `LiveDashboard.tsx` as a distinct "Try
  2-3 free prompts" affordance — separate from the still-deferred $0 `:free`-tier BYOK entry. Built
  end-to-end but **dormant in production** until a real Turnstile site key is provisioned and set as
  `VITE_TURNSTILE_SITE_KEY` in the deploy build env (see `ui/.env.example`).

### Changed

- `.markdownlint-cli2.jsonc` (new), `docs/`: **Markdown lint scope for the recursive shared
  workflow.** The newer `lint-md-links` workflow lints every `.md` file, not only the root ones.
  `docs/plans/` and `docs/handoffs/` (dated working notes) are left out; the rules stay in
  `.markdownlint.jsonc`. Eight hits in four docs are fixed without changing their wording:
  wrapped lines starting with `+`, two bold lines used as headings, and a code fence with no
  language.

- `ui/src/agent/contract.ts`: the three custom `.refine()` messages (component type count,
  Card `child`, acyclic tree) use zod 4's `error` option instead of the deprecated `message`.
  The text is unchanged. typescript-eslint 8.74 reports `message` as `no-deprecated`, which
  failed lint on the grouped npm update. New tests check that each message reaches the parse
  issues.
- CI and GitHub Pages workflows set up Node 24 instead of 22 (estate move to Node 24 only). In the Pages workflow, `pages: write` and `id-token: write` move from the workflow level to the `deploy` job, the only job that uses them. `.github/CONTRIBUTING.md` now says Node.js 24.15+.
- `worker/README.md`, `worker/wrangler.toml`, `worker/package.json`: the Worker is described as it is
  now, covering the BYOK relay, the agent-native routes, the keyless free render and the trial tier.
  It holds two secrets (`OPENROUTER_KEY`, `TURNSTILE_SECRET`), and a visitor's BYOK key is only
  forwarded, never stored. The old "BYOK proxy, holds no secret" description and the story IDs are
  removed. The same claim is now limited to the BYOK relay in `worker/.env.example`,
  `docs/architecture.md`, `docs/cloudflare-runbook.md` (which now also lists the gates on the render,
  trial and agent routes) and the code comments in `worker/src/router.ts` and `worker/src/worker.ts`.
- `worker/src/wellknown/agent-card.ts`: the agent card moves to the A2A v1.0 form (#278).
  `supportedInterfaces` lists `/a2a` over `JSONRPC` for protocol `1.0` first, then `0.3`. **Breaking:**
  the top-level `url`, `preferredTransport` and `protocolVersion` fields are removed (the spec's
  migration appendix A.2 lets a server emit only the current form), so a client that only reads the
  v0.3 card form no longer finds the endpoint there (it can still call `/a2a` with `message/send`).

- `docs/plans/`, `docs/handoffs/` (012–017, 019): neutralized operator-specific wording in the older
  plan/handoff docs — merge-bypass flags, signing-bypass flags, and token-env-unset recipes rewritten
  to describe the gate/requirement instead of the exact command, and closed plan/handoff 015 (which
  already carried its own closure note) got the standard "closed plan, kept as a record" banner. Part
  of the estate-wide clean-up tracked in `ai-agents-research` plan 0013, row O4.
- New `shared/` package (`@agenthud/shared`, first cross-package dependency in this repo, added via
  `file:../shared` in both `worker/package.json` and `ui/package.json`): unifies the `SYSTEM_PROMPT`
  / `RENDER_UI_TOOL_DESCRIPTION` text (byte-identical strings independently duplicated between
  `worker/src/agent/prompts.ts` and `ui/src/agent/prompts.ts`) and the cycle-detection graph
  primitive (near-identical duplicated logic in both `contract.ts` files) — closes #211. Each side's
  own validation SCOPE stays deliberately un-shared (worker's dependency-free `validateBatch`; ui's
  richer zod `A2UIMessageBatchSchema` with Card-shape/envelope/Recording checks). `shared/` ships
  with **zero runtime dependencies by design** — a first attempt at also deriving worker's tool
  schema from a shared zod schema measured a +80 KiB gzip worker-bundle regression (a `file:`
  package's own zod install gets bundled as a second physical copy via wrangler's symlink
  resolution, instead of deduping) — see
  [ADR-0007](docs/decisions/0007-shared-render-ui-package.md).
- The proxy now serves at **`https://agenthud-api.abizz.dev`** instead of its `*.workers.dev` URL;
  `workers_dev`/`preview_urls` are off, and the separate `agenthud-proxy-dev` deploy was removed in
  favour of `wrangler dev` + a local `.dev.vars`. `ui/src/config.ts`'s `PROXY_BASE` updated to match
  (#298).

### Fixed

- `ui/src/DashboardShell.tsx`: **the dashboard stacks on narrow viewports** (#240). Below the `md`
  breakpoint (768px) the A2UI surface takes the full width, the sidebar sits underneath it at a
  fixed 70vh, and the page scrolls; before, the surface shared the row with the fixed-width sidebar.
  From `md` up the layout classes are unchanged (#312).

- `worker/src/body.ts`, `worker/src/mcp/server.ts`: **the shared 1 MiB body cap now covers
  `POST /mcp` and chunked bodies.** `readCappedBody` reads the body stream chunk by chunk and cancels
  it once the bytes pass the cap, so a body without a usable `Content-Length` is no longer buffered
  in full before the check. `POST /mcp` reads its body through the same cap (413 when over) and hands
  the capped bytes to the MCP handler. Found by the review of the A2A validation fix. Test:
  `worker/test/body.test.ts`.

- `worker/src/a2a/handler.ts`: `POST /a2a` JSON-RPC edge cases (#338). A `null` body or a batch array
  now gets `-32600` instead of a runtime 500 or `-32601`; a missing or non-`"2.0"` `jsonrpc` member gets
  `-32600`; a notification (no `id`) gets an empty 202 and starts no render; the body is read under the
  same 1 MiB cap as the other POST routes (413) and the prompt is capped at 8000 characters (`-32602`).

- `worker/src/a2a/handler.ts`, `worker/src/body.ts`: `POST /a2a` follow-up to #344. An `id` that is
  not a string, a number or null (an object, array or boolean) gets `-32600` with `id: null` before any
  render, and a missing or non-string `method` gets `-32600` instead of `-32601` "Method not found:
  undefined". The 1 MiB body cap now comes from one shared `readCappedBody` / `MAX_BODY_BYTES` module
  (#338) instead of a copy in the A2A handler.

- `worker/src/agent/render.ts`, `worker/src/worker.ts`, `worker/src/mcp/tools.ts`,
  `worker/src/a2a/handler.ts`: **the keyless HTTP endpoint now shares the same render seam as the
  MCP/A2A tools** — `handleKeylessRender` previously imported `buildProviders`/`renderFree` from
  `agent/providers.ts` directly, duplicating the provider-build + timeout + fall-through block
  `renderFromPrompt` already owned (the module's own comment claimed "three callers" using the seam
  when only two did). `renderFromPrompt` is renamed `renderFromMessages` and widened to accept a
  full turn history instead of a single prompt string; all three entry points (`worker.ts`,
  `mcp/tools.ts`, `a2a/handler.ts`) now call it exclusively — `worker.ts` no longer imports
  `agent/providers.ts` at all. Pure internal refactor (unchanged external behavior; `keyless.test.ts`
  covers `handleKeylessRender` end-to-end through the public `worker.fetch` and stayed green
  unmodified).
- `worker/README.md`, `docs/decisions/README.md`, `docs/protocols.md`, `docs/UserStory.md`,
  `docs/plans/017-agent-native-discovery.md`: **doc accuracy pass** — `worker/README.md` now
  documents the keyless `POST /agent/render` route (previously undocumented despite shipping live
  since PR #219) including its required env vars/bindings, and no longer lists "keyless mode" as
  wholesale deferred (only the browser UI half is); the ADR index now lists ADR-0005;
  `docs/protocols.md` no longer claims the `dataModelUpdate` data-model channel is unused (it has
  been, since 0.4.0); `docs/UserStory.md` no longer cites a nonexistent `pages.yml` workflow file
  (the real one is `gh-pages.yml`); `docs/plans/017`'s remaining-work table no longer lists 11
  already-shipped rows as open.
- `worker/package.json`, `worker/package-lock.json`: **`vitest` moved to `^5.1.0`** alongside the
  `@vitest/coverage-v8` npm-group bump (PR #327) — `@vitest/coverage-v8@5.1.0` requires its exact
  `vitest@5.1.0` peer, which the group bump didn't move, breaking `npm ci` with `ERESOLVE`. No test
  or config changes needed; typecheck, lint, test and coverage (thresholds unchanged) all pass.
- `ui/package.json`, `ui/package-lock.json`: **`vitest` moved to `^5.1.0`** for the same reason in
  the ui npm-group bump (PR #328, 16 updates incl. `@ag-ui/core` 1.0.4 and `jsdom` 31). No test or
  config changes needed; typecheck, lint, 177 tests with coverage (thresholds unchanged) and build pass.

### Security

- worker: bump `wrangler` to ^4.161.0, which pulls `undici` 7.30.1 (via `miniflare`) and closes
  GHSA-2m5v-pch6-74hx and the other open `undici` alerts in `worker/package-lock.json`.
- `ui/package-lock.json`, `ui/package.json`: **`@a2ui/web_core` pinned to the patched `^0.10.2` line
  via an npm `overrides` entry**, deduping a stray vulnerable `0.9.2` copy (installed only as a
  type-only peer of `@a2ui/markdown-it`) onto `@a2ui/react`'s own already-patched copy — fixes
  [GHSA-72qq-p3r5-f7wq](https://github.com/advisories/GHSA-72qq-p3r5-f7wq) (critical). `npm audit fix`
  also cleared related `dompurify`/`markdown-it`/`browserslist`/`brace-expansion`/`source-map-js`/
  `undici` advisories. `ui` `npm audit`: 10 vulnerabilities → 0 (#292).
- `worker/package-lock.json`: **6 high-severity dev-tooling advisories cleared** via `npm audit fix`
  (all transitive devDependencies pulled in by `wrangler`; no runtime/production impact) — `wrangler`
  4.125.0 → 4.151.1, plus `miniflare`/`sharp`/`undici`/`brace-expansion`/`source-map-js` bumps within
  existing semver ranges. `worker` `npm audit`: 6 high → 0 (#296).
- `ui/package.json`, `ui/package-lock.json`: **forced the nested `zod` copies under `@a2ui/react`,
  `@a2ui/web_core` and `@ag-ui/core` onto the already-patched top-level `zod` via a new npm
  `overrides` entry (`"zod": "$zod"`)** — those three transitive copies were pinned at `3.25.76`,
  below [GHSA-mrhx-c7xc-m3w5](https://github.com/advisories/GHSA-mrhx-c7xc-m3w5) (high; first patched
  `4.6.6`); no `zod` 3.x release fixes it, and the latest `@a2ui/react`/`@a2ui/web_core` (`0.15.0`)
  still declare `zod` `^3.25.76`, so no upstream release clears this either. `npm ls zod` now resolves
  a single `4.6.7` copy everywhere (clears Dependabot alert #106).
- `shared/package.json`, `shared/package-lock.json`: **`vite` forced to `8.2.4` via a new npm
  `overrides` entry** (transitive, pulled in only by `vitest`'s own `^6.0.0 || ^7.0.0 || ^8.0.0`
  range — no direct dependency to bump). Fixes
  [GHSA-587h-7wmj-h5pm](https://github.com/advisories/GHSA-587h-7wmj-h5pm) (high) and five other
  `vite` advisories (GHSA-9jrq-w75r-8gcw, GHSA-rq7h-c2jc-7f22, GHSA-vfpm-58rq-9qcg,
  GHSA-r825-w8mm-5pxw, GHSA-698v-4r3x-3vcv) in `shared/package-lock.json` (Dependabot alerts
  #89/#100/#98/#96/#91/#87). `minimatch` and `@vitest/mocker` (moderate, also open in
  `shared/`/`ui/`/`worker/`) are left for a follow-up — both need a devDependency major bump
  rather than a same-range update.
- `shared/`, `ui/`, `worker/` `package.json` and lockfiles: **that follow-up** (#331). `minimatch`
  forced to `11.0.1` via npm `overrides` in all three packages
  ([GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249), Dependabot alerts
  #118-#120), and `vitest` / `@vitest/coverage-v8` raised to `^4.1.12` in `ui/` and `worker/`
  (resolved within range in `shared/`), which brings `@vitest/mocker` to `4.1.12`
  ([GHSA-xp26-3454-mjgp](https://github.com/advisories/GHSA-xp26-3454-mjgp),
  [GHSA-qxg6-89mg-rqv8](https://github.com/advisories/GHSA-qxg6-89mg-rqv8), alerts #101-#105, #107).
- `shared/`, `ui/`, `worker/` `package.json` and lockfiles: the dev-only `minimatch` override moves
  from `11.0.1` to `11.0.10`, clearing Dependabot alerts #121-#123 (high, first patched `11.0.7`)
  and #130-#132 (medium, first patched `11.0.8`) (#362).

## [0.5.0] - 2026-08-25

### Added

- `ui/src/agent/recording.ts`, `ui/src/recordings/importRecording.ts` + Save/Import wiring:
  **capture-and-share replay** — a live BYOK agent session can now be serialized into the SAME
  recording format the demo replays, so anyone can replay it identically (zero key, zero cost) from a
  file. Live mode gains a **Save** button (downloads the last successful turn as `agenthud-recording.json`
  via a Blob object-URL — no backend, no dependency); Demo mode gains an **Import** control that
  validates the file against `RecordingSchema` (`parseRecordingFile`) and replays it through the
  unchanged `useReplayEngine`. Capture commits **only the winning model attempt** (never a discarded
  fall-through), `asset:` image tokens are kept verbatim and resolved at replay time, and `FALLBACK`
  notes are excluded. One DRY serializer core (`batchesToRecording`) is shared with the (deferred)
  headless-agent path. Adds no new URL, env var, or CLI switch. TDD Red-first for the two pure modules
  (`recording.test.ts`, `importRecording.test.ts`); Save/Import wiring verified by effect. See US-12
  and `docs/plans/019-capture-share-replay.md`.

- `worker/src/wellknown/agent-card.ts`, `worker/src/mcp/*`, `worker/src/a2a/handler.ts`,
  `worker/src/agent/render.ts`, `worker/src/worker.ts`, `worker/wrangler.toml`: **agent-native
  discovery + execution on the edge Worker** — alongside the BYOK relay, three unauthenticated
  agent-facing routes that wrap the keyless free render chain (Cloudflare Workers AI → OpenRouter
  `:free`), needing no visitor key and no new env vars:
  - `GET /.well-known/agent-card.json` — a static **A2A Agent Card** (skills = the two MCP tools;
    `supportedInterfaces` → the live `/a2a`), public + wildcard CORS.
  - `POST /mcp` — a **stateless MCP server** (`@modelcontextprotocol/server`'s `createMcpHandler`, no
    Durable Object) exposing `render_ui` (prompt → A2UI batch) and `validate_a2ui_batch` (structural
    check → `{valid, issues}`).
  - `POST /a2a` — a minimal **A2A JSON-RPC** endpoint; `message/send` renders a prompt into a
    synchronously-completed Task carrying the batch as a `data` artifact (others → `-32601`).

  Both execution endpoints share the `FREE_RATE_LIMITER` and **bypass the browser origin allowlist**
  (agents send no `Origin`). New deps `@modelcontextprotocol/server` + `zod` (the unused `agents` dep
  was dropped — `createMcpHandler` ships in `@modelcontextprotocol/server`); `nodejs_compat` added.
  TDD Red-first for the tool, A2A, card, and validation module logic; routing/origin-bypass verified
  by test and the bundle by `wrangler deploy --dry-run`. See
  [ADR-0005](docs/decisions/0005-agent-native-endpoints.md). Closes #255.

- `ui/src/agent/fallback.ts` + `ui/src/agent/useLiveAgent.ts`: **model fall-through chain** — a Live turn
  now tries the provider's other models (same BYOK key, your chosen model first, capped at 3) when one is
  rate-limited (429), errors (5xx / network), or ignores the `render_ui` tool (renders nothing) —
  first-valid render wins, each fall-through noted in the EventStream. **Stops immediately** on a bad key
  (401/403) or no credits (402) rather than burning retries. `classifyFailure`/`candidateModels` are pure
  (TDD Red-first); reuses the existing validated-batch gate. Closes #210.

- `ui/src/Transcript.tsx`, `ui/src/Composer.tsx`, `ui/src/agent/transcript.ts`: **Live persistent
  conversation transcript + composer** — each turn's rendered surface is retained and stepped through
  with a ◀/▶ pager, one turn at a time (a prior turn shows as a frozen `@a2ui/react` `A2UIViewer`; the
  latest stays the live interactive surface; a new turn snaps to latest); a free-text composer drives
  follow-up turns via `useLiveAgent.sendMessage` alongside the rendered-Button path. Live-only; a fresh
  run wipes the transcript. Reuses `replaySnapshot.accumulate` to fold validated batches into viewer
  props. Live-verified. Closes #195, #209.

### Changed

- `ui/vite.config.ts`: **vendor chunking** — split the eager `react` + `@a2ui` deps into named, cacheable
  chunks (Vite 8 / Rolldown `codeSplitting` groups), so the main chunk drops from ~534 kB to ~122 kB and
  Vite's >500 kB warning clears. The AI SDK stays confined to the lazy `LiveDashboard` chunk (verified via
  the code-split marker check: `streamText` appears only there). No first-load byte reduction — purely
  chunking/caching. Closes #121.

### Removed

- `ui/src/config.ts` + `worker/src/router.ts`: **GitHub Models provider + worker route** — GitHub retired
  GitHub Models on 2026-07-30 (brownouts from 07-16), so the "(via proxy)" GitHub Models endpoint and the
  worker's `github-models` upstream (both would 404) are dropped; the edge proxy now relays Google only.
  Docs (architecture, `worker/README`, README, US-6) updated to match. #165.

### Fixed

- `ui/src/useReplayEngine.ts`: the replay `render` now resolves `asset:<name>` image tokens (mirrors
  `useLiveAgent`), so a **captured** recording's asset tokens replay as real images instead of
  unfetchable `asset:` URLs. Latent until capture-and-share (Added, above) exposed it — the demo's
  `overview.json` is pre-resolved at build time, so this is a no-op for it. Phase 0 of arc 019.

- `ui/src/agent/applyA2UIEvent.ts`: **a split `surfaceUpdate` no longer blanks the live surface** — @a2ui
  v0.8 resolves child references *within a single* `surfaceUpdate` message, so a model that spreads its
  components over several updates renders nothing ("Component 'root' references non-existent component
  ID 'generalTab'") even though the batch is complete. `coalesceSurfaceUpdates` folds every update of a
  surface into one message (first update's position; a re-declared id keeps its position with its last
  definition) before validation and render. Caught by the unattended live E2E: **3 of 4** gpt-4o-mini
  runs on a tabbed settings prompt failed this way, all with structurally complete batches. TDD
  Red-first. The replay path already solved the cross-batch case in `replaySnapshot.accumulate`, whose
  "the live agent emits one complete batch already" note was the wrong assumption.

- `ui/src/agent/assets.ts`: **an invented `asset:` token no longer emits a failed request** — a model
  reaches for tokens the prompt never offered (observed: `asset:product1-image` on a gallery prompt);
  the unresolved `asset:…` URL reached the DOM as an image src, so the browser logged
  `net::ERR_UNKNOWN_URL_SCHEME` and painted a broken image. Unknown tokens now fall back to an inline
  data-URI placeholder (`PLACEHOLDER_ASSET`) — layout intact, zero network requests. TDD Red-first.

- `ui/package.json`, `worker/package.json`, `.github/dependabot.yml`: **unbreak CI + the Pages deploy** —
  the auto-merged `typescript` 6.0.3 → 7.0.2 bump (#223/#222) made `npm ci` unresolvable in both
  packages (`typescript-eslint@8` peers at `<6.1.0`), so CI, the Pages deploy, and every local install
  failed. TypeScript is pinned back to `~6.0.3` and TS majors are now dependabot-ignored until
  typescript-eslint supports them. `@cloudflare/workers-types` moved `^4` → `^5` (wrangler ≥4.110 peers
  on ^5) and its now-inverted major-ignore was dropped.

- `ui/src/replaySnapshot.ts`, `ui/src/agent/transcript.ts`, `ui/src/Transcript.tsx`: **frozen transcript
  turns keep their data-bound values** — `accumulate` now folds each `dataModelUpdate` seed into the surface
  snapshot **and** passes it through the rendered batch, so a stepped-back turn's path-bound CheckBox/Slider
  (and the Demo replay's seeded controls) render with their values instead of at defaults. The
  ValueMap→object fold is pure (TDD Red-first); "layer 2" (a visitor's live edits before the turn froze)
  stays deferred (YAGNI). Closes #206.
- `ui/src/agent/prompts.ts`: **live-rendered CheckBox/Slider are now interactive** — the system
  prompt taught only *literal* value bindings (`literalBoolean`/`literalNumber`), which render frozen;
  it now teaches `path` bindings + a `dataModelUpdate` seed so the renderer's two-way binding lets
  the visitor toggle/slide (the Live analog of the Demo fix in #173). Live-verified. Closes #183.
- `ui/src/index.css`: `usageHint: "header"` images are exempt from the 280px universal cap (banners).

## [0.4.0] - 2026-07-06

### Fixed

- `ui/src/index.css`: **A2UI tab buttons no longer show a whitish block** in either theme — the
  controls are `<button>`s whose UA chrome (ButtonFace bg, black border) survived the library's
  `all: revert` reset; fully stripped + `:focus-visible` outline (#177).
- `ui/src/replaySnapshot.ts`: replay no longer emits an **empty `surfaceUpdate` for begin-only
  "(surface init)" events** (rejected by `@a2ui`'s `min(1)` → "A2UI render error" in the log) (#177).
- `ui/src/CatalogViewer.tsx`: the Catalog modal **closes on Escape and backdrop click** (inner clicks
  stay open) and gains dialog a11y — `role=dialog`, `aria-modal`, accessible names (#178).
- `ui/src/ModeToggle.tsx`: the Demo|Live switch uses **`aria-pressed` toggle buttons** — the previous
  `tablist/tab` markup was an incomplete ARIA pattern that hid the buttons from `role=button`
  queries (#179).

- `ui/src/index.css` + `ui/src/agent/prompts.ts`: the **q7_ avatar no longer renders oversized on the
  Live tab** — live models often omit `Image.usageHint`, so all surface images are now capped at 280px
  (hint-specific sizes still apply) and the system prompt requires `usageHint` (`avatar` for
  `asset:qte77-avatar`).
- `ui/src/recordings/index.ts`: Demo **tree-mode replay no longer breaks on unvisited branches** —
  append-mode root patching is now seeded with the segments the visitor actually played, so a path
  like repos → details → plugins → filters renders instead of failing the processor's referential
  check on ids from the never-played tabs segment ("references non-existent component ID
  'divider-3'/'tabs-section'"). TDD Red-first (synthetic + real-recording regression tests).
- `ui/src/DashboardShell.tsx` + `ui/src/App.tsx`: the replay **breadcrumb no longer pushes/compresses
  the header** on deep paths — the middle header slot is shrinkable and the path truncates with an
  ellipsis (full path on hover via `title`); header height and controls stay constant.

### Added

- `ui/src/agent/conversation.ts` + `ui/src/agent/useLiveAgent.ts`: **live turn memory** — after each
  turn a compact assistant summary of the render (Text literals + Button action names, ≤1200 chars)
  is appended to the history, so follow-up turns actually see what was rendered (real continuity
  instead of "multiple single-turns"). #156 Stage 2 (memory half).
- `ui/src/LiveDashboard.tsx`: **submittable default prompt** — "Output an interactive fairytale"
  ships as the field's initial value (Run works untouched; first focus clears it; typed text survives
  refocus). `DEFAULT_PROMPT` exported for tests (#179).
- `ui/src/DashboardShell.tsx` + `ui/src/index.css`: **follow-up-turn feedback** — while a live turn
  streams over an existing surface, it dims (`pointer-events: none`, so stale buttons can't be
  clicked) and a pulsing branded "Generating…" chip shows; reduced-motion gated (#180).
- `docs/testing.md`: **headless live-BYOK E2E recipe** — dev server + `ui/.env` prefill + patchright;
  retires the "live E2E is manual-only" constraint (the old "no SSE observable" was a 404/402
  misdiagnosis). Verified: prompt → render → rendered-button click → second agent turn.
- **Demo controls are now interactive** — rendered A2UI **Buttons drive the decision tree** (the
  recording's tree choices declare their triggering action via a new optional `TreeChoice.action`;
  clicks route through the same `actionBridge` Live uses — e.g. the rendered "Apply" plays the
  results segment), and **CheckBoxes/Slider actually toggle/slide**: `overview.json` switched from
  literal to **`path` bindings** with `dataModelUpdate` seeding (contract union extended — TDD
  Red-first), letting the renderer's built-in two-way binding do the work; the Slider also gained a
  real `minValue`/`maxValue` range (the library defaults `max` to 0, pinning it). Input state is
  local demo state (results stay pre-baked).
- **Motion / alive states (CSS-only, no new deps)** — newly-mounted A2UI cards/images/buttons get a
  subtle entrance animation (`qte-enter`, 220ms; only NEW components animate thanks to stable-id
  keying), and the Live surface shows a **branded shimmer skeleton** (`ui/src/SurfaceSkeleton.tsx`,
  via `A2UIRenderer`'s `fallback`) from Run-click until the first `render_ui` batch lands — never over
  an existing surface on follow-up turns. Gated by the existing global `prefers-reduced-motion` rule.
  Plan 008 PR3 (the streaming-log cursor was cut as redundant per KISS review).
- **Interactive live agent (onAction MVP)** — rendered A2UI **Buttons now work** on the Live tab:
  a click routes through `A2UIProvider`'s `onAction` → `ui/src/agent/actionBridge.ts` → one
  follow-up agent turn with the full conversation history (`ui/src/agent/conversation.ts`,
  TDD Red-first), re-rendering the surface. `runLiveAgent` switched `prompt` → `messages`
  (one forced `render_ui` call per turn unchanged). Demo clicks stay no-ops (no handler
  registered). #156 Stage 1, per plans 007/008.

### Changed

- `ui/src/theme/a2uiTheme.ts` + `ui/src/index.css`: the **A2UI render surface is now themed**
  (EyeRest-branded). The `@a2ui` catalog rendered unstyled because its default theme references CSS
  vars this app never defined; we route Card/Button/Tabs/Text/Image to our own `qte-*` class hooks
  (via `A2UIProvider`'s `theme` prop) and style them from the existing `@theme` tokens — elevated
  rounded cards, a real type ramp (Inter), hover/tab-active states, and usage-hint-sized images
  (the demo avatar was rendering unconstrained). Dark/light aware; `.qte-*` scoped to `.a2ui-surface`.
  Plan [008](docs/plans/008-a2ui-generative-ui-parity.md) (PR1 of the generative-UI parity roadmap).

## [0.3.0] - 2026-07-04

### Added

- `ui/src/DashboardShell.tsx`: footer **build badge** — shows `v{version} · {short-sha}` linked to
  the exact GitHub commit the deploy was built from (gh-pages injects `github.sha` via
  `VITE_BUILD_SHA`; local builds show `dev`), so deployed builds are distinguishable.
- Header links to the GitHub **Repo** and **Issues** (octocat icon + text), on both the Demo and
  Live pages.
- `ui/src/EventStream.tsx`: the AG-UI events panel shows a one-line hint ("Run a prompt to see the
  live event stream") before the first run, instead of an empty box. Closes #118.
- Edge proxy (`worker/`): a BYOK pass-through Cloudflare Worker that relays the non-CORS endpoints
  (GitHub Models, Google) server-to-server, so they work in-browser from the static site with the
  visitor's own key. Holds no secret; fixed upstream allowlist (no open proxy); CORS limited to
  the gh-pages + localhost origins. The dropdown gains "GitHub Models (via proxy)" / "Google (via
  proxy)"; set `PROXY_BASE` after `wrangler deploy` (`worker/README.md`). Delivers the CORS-relay
  half of US-6 / ADR-0001; the keyless variant stays deferred.
- Edge proxy hardening — a per-IP **rate limit** (100/60s) + request **observability** logging, and
  structured upstream-failure handling (**502** with CORS). Docs: a
  [Cloudflare/Wrangler runbook](docs/cloudflare-runbook.md) and an end-to-end
  [architecture diagram](docs/architecture.md).
- **Edge proxy deployed + live** — the BYOK proxy is deployed; the "GitHub Models (via proxy)" /
  "Google (via proxy)" options now work in-browser (`PROXY_BASE` wired, no longer experimental),
  with a connection-panel disclaimer on BYOK key handling (forwarded, not stored; `sessionStorage`,
  cleared on tab close). Worker hardened further — 1 MiB request-body cap (**413**), `set-cookie` /
  hop-by-hop stripping, `compatibility_date` 2026-06-29, declarative `wrangler.toml`
  (`workers_dev`, `preview_urls = false`, logs + traces). Closes #97.
- **Dev-only `ui/.env`** — `VITE_BYOK_*` prefill the Live connection and `VITE_PROXY_BASE` points the
  proxy at a local `wrangler dev` worker; read only in dev (tree-shaken from prod builds), `ui/.env`
  gitignored. See `ui/.env.example`.
- **Strict typing + type-checked linting** — `noUncheckedIndexedAccess` / `exactOptionalPropertyTypes`
  (+ more) on both tsconfigs, and `strictTypeChecked` ESLint with a complexity gate on `ui/` and
  `worker/`.
- **Self-hosted live images** — `ui/src/agent/assets.ts` (`ASSET_MAP` + `resolveAssets`) maps
  `asset:<name>` tokens to bundled, base-path-correct URLs (the runtime counterpart to the demo's
  build-time replace; zero external requests). Tokens: `asset:qte77-avatar`, `asset:github-mark`; the
  live `SYSTEM_PROMPT` lists them so the model references a real bundled image instead of inventing a
  URL. Part of #129.

### Changed

- **Live layout:** the right sidebar is now a **3-pane exclusive accordion** (native `<details name>`)
  — **Connection / Prompt / Events**; opening one collapses the others. The BYOK connection settings
  *and* the prompt composer both live in the sidebar, so the center column is **only the A2UI
  surface**. The events panel scrolls **internally** (absolute-positioned within its `<details>`)
  instead of overflowing past the footer; its log summary now reads "{n} components, {m} types".
  `ui/src/DashboardShell.tsx` + `ui/src/LiveDashboard.tsx` + `ui/src/EventStream.tsx`.
- **Live model field** is now a `<select>` of curated per-provider models + a **Custom…** option that
  reveals a free-text input (mirrors the provider picker; any id still accepted) — was a bare
  free-text input. `ui/src/config.ts` `Endpoint` gains `models?: string[]` with per-provider
  `verified <date>` freshness markers. `ui/src/LiveDashboard.tsx`. Part of #129.
- The Demo and Live dashboards now share one `DashboardShell` (header, A2UI surface, event sidebar,
  footer) instead of duplicating it — no behavior change; the Live tier's AI SDK stays lazy-loaded.
- Header logo mark adopts the shared `brand-mark` style (neutral `--color-text`, theme-adaptive,
  28px) for parity with the qte77 sibling sites — was amber/22px.
- Edge proxy CORS allowlist is **environment-gated** — production allows only
  `https://qte77.github.io`; localhost is added only in dev (`ALLOW_LOCALHOST`).
- `Together` provider base URL → `api.together.ai/v1` (the `.xyz` host is no longer documented).
- `ui/src/config.ts`: refreshed the curated BYOK model-id suggestions to current provider ids
  (`verified 2026-07-04`) — the prior 2024-era ids had gone stale and 404'd (e.g. OpenRouter
  `anthropic/claude-3.5-sonnet` → "No endpoints found"). DeepSeek switched to `deepseek-v4-*`
  (`deepseek-chat`/`-reasoner` retire 2026-07-24); "GitHub Models (via proxy)" ids refreshed but
  flagged in-code + `ui/.env.example` as retiring 2026-07-30. Also synced the two out-of-band model-id
  examples in `ui/.env.example` and `ui/src/LiveDashboard.tsx` (`MODEL_PLACEHOLDER`).
- Docs: YAML frontmatter + reference-style links across `docs/`; headless UI testing via patchright
  documented in `docs/testing.md`.
- Docs: proxy URL references now point at `ui/src/config.ts` (the single source of truth) instead of
  a placeholder host; the README links the edge proxy ([`worker/README.md`](worker/README.md)) +
  env-var docs ([`ui/.env.example`](ui/.env.example)) and corrects the BYOK key note — the API key is
  held **in memory only**, not `sessionStorage`.
- `ui/src/agent/contract.ts`: the A2UI contract now validates that a `Card` carries a single string
  `child` (not `children`), so a model's malformed Card is rejected at the boundary with a clear
  error instead of throwing mid-render and silently blanking the surface (the #127 bug class).
  Part of #129.

### Removed

- `ui/src/config.ts`: the Live connection dropdown no longer offers **Mammouth** or **Azure OpenAI**
  — neither works from the static site (no browser CORS, and no safe fixed proxy upstream: Azure's
  per-resource host would be an SSRF risk). Don't offer broken choices; use **Custom…** to point at
  your own endpoint. Closes #117.

### Fixed

- Live agent robustness: `ui/src/agent/applyA2UIEvent.ts` now **surfaces A2UI contract violations in
  the event log** (Red-tested) instead of skipping a rejected batch silently — a failed live batch no
  longer blanks the surface with no explanation. The `SYSTEM_PROMPT` also asks for **one complete
  `render_ui` call** and forbids empty `children`/`tabItems`/`components` (gpt-4o-mini sometimes split
  the UI across partial calls or left an array empty, which `@a2ui` rejects). Part of #129.
- Live agent: the `SYSTEM_PROMPT` now documents the **exact prop shapes for the full A2UI catalog**
  (Button `child` + `action` object, Image `url`, Slider bare `minValue`/`maxValue`, Tabs `tabItems`,
  CheckBox), so the model emits valid A2UI for rich UIs instead of mis-shaping the interactive/media
  components. Decision recorded in [ADR-0003](docs/decisions/0003-live-catalog-instruction.md)
  (curated reference vs `@a2ui` schema injection). Part of #129.
- Live agent: the `SYSTEM_PROMPT` now requires the **top component's id to be `root`** (matching
  `beginRendering.root`). A live GitHub Models run on gh-pages showed the model setting `root: "root"`
  while naming its top component `card1`, so the renderer found no root and painted a **blank surface
  with no error**. Also corrected stale docs (`docs/architecture.md` `PROXY_BASE` location + a new
  "A2UI render pipeline" section; ADR-0001 in-memory key + `ui/` path). Part of #129.
- A2UI **value bindings** now use typed literals — `literalString` / `literalNumber` /
  `literalBoolean` — instead of a bare `literal`. The `@a2ui` message schema rejects bare `literal`
  on typed bindings (`Slider.value`, `CheckBox.value`), so interactive components **threw mid-render
  and never painted** (demo + live). Fixed across `ui/src/recordings/overview.json` and the live
  system prompt; guarded by a real-`@a2ui` contract test. See `docs/protocols.md` (v0.8). Part of #129.
- GitHub octocat uses GitHub's actual **black/white** marks (vendored `#181717`/white SVGs from the
  qte77 brand kit), swapped by theme per GitHub's brand guidelines — never recolored.
- Demo replay: a single-segment path now keeps its **cumulative** root, so a chosen decision
  renders **all** of its cards, not just the last. The per-event root patch was stripping cards
  added by earlier batches in the same segment (additive `surfaceUpdate`s rely on the @a2ui
  processor's cumulative component map).
- Live robustness: `streamText` now forces **exactly one `render_ui` call** —
  `toolChoice:{type:'tool',toolName:'render_ui'}` + `stopWhen: stepCountIs(1)` — so the model can't
  print the A2UI batch as prose (token flood, nothing renders) or split it across calls. The contract
  (`ui/src/agent/contract.ts`) also rejects a **cyclic** component tree (3-colour DFS over the
  child-reference graph), and the `SYSTEM_PROMPT` adds no-cycles / define-every-id rules. Consecutive
  `TEXT_MESSAGE_CONTENT` deltas are coalesced into one event-log row. Part of #129.
- Demo replay no longer floods the log with `@a2ui` **"references non-existent component ID"** errors:
  `@a2ui` validates each `surfaceUpdate` **in isolation** (every referenced id must be in that same
  message), but the demo replays incremental deltas that reference cards defined in earlier batches.
  `ui/src/replaySnapshot.ts` folds each delta into a running snapshot and re-emits one **self-contained**
  `surfaceUpdate` per step. Recorded in
  [ADR-0004](docs/decisions/0004-self-contained-replay-snapshots.md). Closes #141.

## [0.2.0] - 2026-06-21

### Added

- BYOK connection: a preset endpoint dropdown of OpenAI-compatible providers (OpenRouter, Groq,
  Together, Fireworks, DeepSeek) plus a Custom option; non-CORS endpoints (GitHub Models, Google,
  Mammouth, Azure) are listed but flagged **experimental** with a runtime CORS warning. (#81)
- Release flow: `tag-release` auto-tags `vX.Y.Z` when `ui/package.json`'s version changes on
  `main`, and `publish-release` cuts a GitHub Release from the matching CHANGELOG block;
  documented in CONTRIBUTING. (#83)

### Changed

- Moved the frontend into a `ui/` subdirectory (matching `qte77/paperverse`); tests now live in a
  flat `ui/tests/` importing source via `../src/…`. CI, GitHub Pages, and Dependabot updated for
  the new layout. (#82)

### Removed

- Orphaned hero mockup SVG (`assets/mockup-prototype.svg`), unreferenced since the README
  restructure. (#80)

## [0.1.0] - 2026-06-21

### Added

- Live **BYOK** agent mode (in-browser, static): the Vercel AI SDK (`ai` + `@ai-sdk/openai`)
  calls an OpenAI-compatible endpoint with a `render_ui` tool whose schema is the zod A2UI
  contract; streamed tool calls feed the shared `applyA2UIEvent` seam, so a live LLM drives
  the same surface as replay. Demo | Live header toggle; key held in `sessionStorage` only.
  The AI SDK is code-split — loaded only when Live mode is opened. (Closes #51)
- Brand `q7` logo-mark favicon + in-page header mark with a wordmark sub-tagline
- Centered max-width app layout with a footer linking the repo
- `<meta name="description">` for SEO / social previews
- Self-hosted demo avatar (vendored qte77 brand neutral mark) — the demo makes zero external requests
- Repo community-health files (CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, GOVERNANCE, SUPPORT, PR template) and a Conventional Commits `.gitmessage`
- `docs/README.md` index and markdownlint + lychee config for the lint check
- EyeRest brand theming: Tailwind v4 `@theme` tokens with a light/dark/system toggle (◐/○/●), inline anti-FOUC guard, and self-hosted Inter + JetBrains Mono (Fontsource, latin subset)
- Validated `zod` contract for A2UI message batches + recordings (`src/agent/contract.ts`)
- Shared `applyA2UIEvent` render seam — replay and the future live agent use one path
- ESLint flat config + `lint` script; CI workflow (typecheck + lint + test + build)
- ADR-0001: agent runtime stack (TS-only vs Pydantic)
- Vite + React 19 + TypeScript project scaffold with Tailwind v4
- A2UI surface rendering via `@a2ui/react` (A2UIProvider + A2UIRenderer)
- AG-UI event replay engine (`useReplayEngine` hook) with setTimeout-based timing
- EventStream sidebar with color-coded AG-UI event badges and timestamps
- A2UI component context shown per TOOL_CALL (component types + count)
- Pre-baked recording with 10 segments using 10 of 18 A2UI catalog components
  - Card, Column, Row, Text, Image, Divider, Tabs, CheckBox, Slider, Button
- Decision tree navigation with 10 nodes and branching paths
  - Each choice plays a segment with different A2UI component compositions
  - Components accumulate on the surface across choices (append mode)
  - Decision history with prompt, chosen label, and component hint
  - No dead ends — every leaf connects back to other branches
- 5 repos: Agents-eval, RAPID-spec-forge, ai-agents-research, polyforge-orchestrator, claude-code-utils-plugin
- Results segment showing filtered repo cards after applying filters
- Play All mode for full linear playback
- Start over to reset to decision tree root
- Segment markers on STEP_STARTED events for filtering
- Recording index with segment extraction, filtering, and root patching
- Catalog Viewer modal listing all 18 standard components with first-party reference links
- Replay mode badge indicating pre-defined sequence
- Dark theme with custom Tailwind theme tokens
- GitHub Pages build support (`vite.config.ts` base path)
- `onComplete` callback on replay engine for tree navigation

### Changed

- Bumped `@a2ui/react` to 0.10 and pinned all CI / CodeQL / Pages actions to full SHAs
- Co-located tests next to their sources; streamlined the README and docs
- Streamlined the demo to the single decision-tree tour; removed the three redundant linear tours and the `TourSelector`
- Replaced the dark-navy theme and blue accent (`#38bdf8`) with the EyeRest brand palette (zero-blue, warm amber)

### Fixed

- GitHub Pages deployment — the workflow was failing to start; actions are now SHA-pinned
- lint-md-links check — was failing to start; the repo Actions allowlist now permits the reusable workflow
- Added `src/vite-env.d.ts` so `*.css` side-effect imports typecheck (`tsc -b` was failing)
- Lowercased the Vite build target to `es2022` (lightningcss rejected `ES2022`)
- A2UI v0.8 message format: component type as wrapper key, values as `{ literal: ... }` objects
- List component replaced with Column+Row (List guard expects resolved children, not items)
- Error handling in replay engine (try/catch around processMessages)
- Root Column children patched to only reference defined IDs in single-segment playback
- beginRendering always injected for segment playback (processor needs root ID)
- Stale closure in Play All / tree transitions (playTrigger counter pattern)
- Replay loop prevention (lastHandledTrigger ref)
