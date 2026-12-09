# Prompt-cache column in the /orch pane: each agent's cache lifetime left, main included

Date: 2026-12-09 · Branch: `fix-handover-unwritable-root` · Card P6 · Mod version: rides the same PR as the handover plan, whose Task 5 bumps 0.3.17 → **0.3.18**. One bump per PR is enough, so this card bumps nothing. If the handover PR has already merged when 6b finishes, the orchestrator bumps to 0.3.19 in a new PR.

## Goal

Each row of the Orchestrator pane (terminal and desktop, main included) shows how long its prompt cache has left:

- **Format:** `remaining/total`, for example `35m/1h` or `3m/5m`. Under a minute it reads `<1m/5m`. Once the cache has lapsed it reads `-/5m` or `-/1h`.
- **Colour:** green (`success`) while warm, red (`error`) once lapsed.
- **No lifetime, no cell.** When the last request carried no lifetime, or no request has been seen, the row shows nothing. The mod never guesses.
- **Minutes** are whole minutes rounded down, so the cell never says more time is left than there is.
- **The pane redraws on a 15-second tick** while any row's countdown is moving, so the number goes down and turns red on time.

## Baseline

Taken from the handover plan (`b7501c5`): 689 pass, tsc exit 0, validate passes. Tasks 1 and 2 of that plan have since landed (`75d1b4f`, `7ea9bab`), and Task 3 is in flight in `hooks/register.tsx` and `hooks/register.test.ts`. **Before writing any test, the 6a implementer runs the three gates once and records the counts.** Task 3's work in progress may show up in that run, which is expected. The known flake (`engine-assigned names > a renamed agent is told its registered name once, at the next turn end`) still applies: re-run it once before investigating.

## Global invariants (every task)

- **TDD always, no exceptions.** Write the failing test first, run `claude plugin test .`, and watch it fail for the expected reason. Then implement until it passes. Pass this rule on to any sub-agent. Only README/SKILL text is exempt.
- **Commits and PRs:** never put a Claude session link (`https://claude.ai/code/session_…`) or a `Claude-Session:` trailer in a commit message, PR description or PR comment. Keep `Co-Authored-By` and "Generated with Claude Code".
- **Who commits:** implementers never stage or commit. The orchestrator alone commits.
- **Python:** scripts, if any, use a PEP 723 block and `uv run`, with no heredocs.
- **Don't break existing tests.** This plan rewrites none. The terminal cache cell is drawn only when some row has a cache mark (D4), so `terminal: the model cell narrows the timeline by 17 columns` (RT:2459-2468 at `7ea9bab`) stays as it is.
- **Hooks never throw.** Guard with try/catch and fall through. A timer callback swallows its own errors.
- **Carried over:**
  - `$` is passed only to top-level functions in `register.tsx`.
  - No state is written while drawing, and the render never awaits `$.session.messages`. The new cell reads only `row.cache` and the `now` the render already has (R:2544).
  - Every `$.state` key is declared in `PluginState` (TY:162-193). **No new `$.state` key:** the mark lives on `AgentRow` as `cache`, which `state.json` already carries whole (R:385-391, `persist`).
  - Every mod send goes through `sendOwn`, and every mod spawn or stop through `callOwn`. This card sends and spawns nothing: `grep -n 'session.send' hooks/register.tsx` and `grep -n 'agent.spawn(' hooks/register.tsx` show the same single lines as before.
  - Timers never send. The new tick only calls `$.ui.invalidate('ui.render')`.
- **Gates after every task:** `claude plugin test .` (count = previous + new, 0 fail), `npx -p typescript@5.6.3 tsc -p .` (exit 0), `claude plugin validate .` (passes).

## Facts (sources)

These shorthands name the sources:

- **B:** the 2.1.340 engine types the card points to, `/private/tmp/claude-501/bundled-skills/2.1.340/82de2255ffd6d28ec096381d82ecc0c3/plugin-authoring/types/claude-code.d.ts`.
- **T:** the repo's `.claude-plugin/types/claude-code/index.d.ts`.
- **R:** `hooks/register.tsx`. **RT:** `hooks/register.test.ts`.
- **C:** `hooks/core.ts`. **CT:** `hooks/core.test.ts`.
- **V:** `hooks/view.ts`. **VT:** `hooks/view.test.ts`.
- **TY:** `types/index.d.ts`.

R and RT line numbers are at `7ea9bab` (R 2,984 lines, RT 6,885 lines). Task 3 is moving them now, so **anchors are by function name**, with line numbers only as a guide. C, V and TY are idle: their line numbers are current.

### Where per-request data comes from

- **F1. `AgentRequest`** (B:534-569) is `{ at: number; model: string; effort?; cacheTtl?: '5m' | '1h' }`.
  - `at` is the send time in `$.clock.now()` milliseconds, the moment the lifetime counts from.
  - `cacheTtl` is "how long from `at` the cache holds what it wrote, the shorter when it wrote both; when it only read, what the agent's last write was given". It is "absent where it neither read nor wrote, or no lifetime was reported. A progress summary reading the same prompt later renews it unseen."
  - The doc's example: `ttlMs = cacheTtl === "1h" ? 3_600_000 : 300_000; leftMs = at + ttlMs - now`.
- **F2. The only way a mod gets it is `AgentInfo.lastRequest?: AgentRequest`** (B:309-313), "the last request of its loop that the API began to answer; absent before the first, and for a teammate in a pane of its own".
  - `AgentInfo` is "a subagent or a teammate" (B:189-193), as `$.agent.list()` returns it (B:4582). **Main has no `AgentInfo`, so it has no `AgentRequest`.**
  - `grep -n 'AgentRequest\|lastRequest\|cacheTtl' B` hits only B:288, B:313, B:538-568 and B:16057.
  - `turn.step`'s input (`TurnStepInput`, B:22002-22050) and result (`TurnStepResult`, B:22068-22108) carry no `at` or `cacheTtl`.
- **F3. Main's lifetime can be derived from the step's usage.**
  - `TurnStepResult.usage: TurnUsage | null` (B:22107).
  - `TurnUsage` (B:22235-22255) adds `ephemeral_5m_input_tokens?` and `ephemeral_1h_input_tokens?`: "the part of `cache_creation_input_tokens` written for five minutes / one hour … present with each other or not at all: absent where no write named its lifetime".
  - The `turn.step` hook already stamps `stepStart = await $.clock.now()` before `yield* next(e)` (R:2173). That is the request's start, the same clock `at` uses.
  - Deriving the lifetime with F1's rules (shorter of two writes, a read-only request keeps the last write's lifetime, nothing when no lifetime is named) gives main the same mark an `AgentRequest` would.
- **F4. The repo's engine types lack all of it.**
  - T is `// Written by Claude Code 2.1.312.` (T:1). It has no `AgentRequest`, no `lastRequest` and no `ephemeral_*` on `TurnUsage` (`grep -n 'lastRequest\|AgentRequest\|ephemeral_' T` hits only an unrelated T:17947-17948).
  - T is engine-written on each load and git-ignored (`.gitignore`: `.claude-plugin/types/`). `tsconfig.json` includes it (`"include": [".claude-plugin/types", "hooks", "types"]`).
  - `claude --version` is 2.1.340 here, so T may be regenerated to B's content at any load. **The mod's code must compile against both.**
- **F5. How the mod reads the engine's list today.**
  - `sync` (R:1595-1640) calls `$.agent.list()` every `SYNC_MS` = 30 s (R:96, timer at R:2093 in the `session.start` hook).
  - `registeredName` (R:990-1008) is the precedent for reading the list off a hook's path: `void registeredName($, id, e.name)` (R:2163), "the Agent result and the pane never wait on the engine's list". It is guarded by try/catch, patches the row and persists.
  - RT's `a slow agent list never holds the spawn` (RT:5747) pins that pattern.
- **F6. The step hook** (`on('turn.step', …)`, R:2171-2240):
  - `stepStart` (R:2173). `if (!res.usage) return res` (R:2175).
  - `before` = the row before this step (R:2193).
  - `ran = { model, effort }` (R:2192) is patched in the same `update` as `recordStep` (R:2198-2201).
  - Task 2 of the handover plan changed only the threshold block after `checkMain`, and Task 3 touches only the `agent.spawn` hook. **The `ran` line, the `update` after it, `sync`, `session.start` and the Pane render are outside both.**

### What the pane draws and when it redraws

- **F7. Both pane trees are in R**, in `on('ui.render', { component: 'Pane', requestId: PANE }, …)` (R:2538 onward). `now = await $.clock.now()` (R:2544).
  - **Desktop** (`if (e.surface !== 'terminal')`, R:2597): each row is a `Button` keyed `agent:<id>` holding Texts in this order: colour dot, label, `↻`, `+N done`, model (dim), tokens `{fmtTokens}/{fmtTokens} {pct}% ` coloured `tone[level(...)]` (R:2715), emoji, status.
  - **Terminal:** the widths `NAME`, `MODEL = 17` and `FOLD = 2` (R:2772-2776), and `width = Math.max(8, cols - NAME - 7 - 14 - MODEL)` (R:2777). The row Box is keyed `row.id` (R:2926): indent, fold, the name Button, tokens `padStart(6) + ' '` (R:2935), model, timeline, status. The time-axis line starts with `' '.repeat(NAME + 7 + MODEL)` (R:2947).
  - V holds only pure helpers (`modelLabel` V:106, `statusStyle` V:128). C holds data logic. **So the rendered cell is R's job, and its formatting is V's.**
- **F8. Colours.** `tone = { ok: 'success', warn: 'warning', hot: 'error' }` (R:2551) is used on both surfaces. Green = `success`, red = `error`, both theme keys.
- **F9. Redraw.**
  - A `ui.render` hook re-runs "once per input value (props, viewport width), plugin load or `$.ui.invalidate("ui.render")`" and "on a write of `$.state` it read while drawn" (T:4111-4118, B:5914-5922).
  - The mod never calls `$.ui.invalidate`: `grep -n invalidate hooks/` has no hit.
  - `sync` persists only when it changed a row (R:1616). **So nothing redraws the pane on a clock today:** an idle session's pane, terminal time axis included, stands still.
  - `$.ui.invalidate: (event: InvalidatableEventName) => void` exists in T (T:2396) and B (B:3231). `'ui.invalidate': { event }` is a hookable event (T:7209-7211), so a test can record it.
- **F10. The test world** (RT:13-283):
  - `w.agents` is what `agent.list` answers (RT:30, RT:123-126). Its element type is `{ id; name?; teammateId?; status? }`.
  - The world's `turn.step` answers `usage` with `cache_creation_input_tokens: 0`, `cache_read_input_tokens: tokens - 10` and **no `ephemeral_*` fields** (RT:265-281). So no existing test produces a cache mark, and existing pane text is unchanged.
  - `mountPane($, surface, bodyColumns)` (RT:365-366). The `model and status` describe has `rowText`, `termRow`, `walk`, `own` and `textOf` (RT:2328-2345).
  - `w.clock.advance(ms)` fires `every` timers. `w.clock.settle()` settles unawaited work (RT:5747-5760).

## Decisions (every open question)

- **D1. Storage: an `AgentRow` field, `cache?: CacheMark`, where `CacheMark = { at: number; ttl: '5m' | '1h' }`.**
  - Rows are already read by the render and persisted whole, so no atom and no new `$.state` key are needed.
  - `cache` absent = show nothing. A mark survives a reload in `state.json` (absolute epoch ms).
  - After a main `/clear`, `restore` brings main's old mark back. The resume prompt's first step overwrites it seconds later, so nothing clears it specially.
- **D2. Subagents: `AgentInfo.lastRequest` only. Main: derived from its step's usage (F3).** One source per row kind.
  - Subagents are read at two points:
    1. **Off the step's path after each subagent step:** `void noteRequest($, id)`, mirroring `registeredName`, so a slow list never holds a step.
    2. **In every `sync`,** from the list `sync` already fetched (no extra engine call). This catches the "progress summary renews it unseen" case and agents between steps.
  - **No fallback to derivation for subagents.** On an engine whose list has no `lastRequest` (2.1.312), subagent rows show no cell, and main still does.
- **D3. Mapping rules (pure, in C).**
  - **`cacheOfRequest(req)`:** `req?.cacheTtl` gives `{ at: req.at, ttl: req.cacheTtl }`. Otherwise `undefined`.
  - **`applyRequests(rows, listed)`:** for each non-main row whose id is listed with a `lastRequest`, set `cache = cacheOfRequest(lastRequest)`. A `lastRequest` with no `cacheTtl` clears the mark: the latest request had none.
    - Rows not listed, or listed with no `lastRequest`, keep their mark. A finished agent's mark then lapses on its own.
    - It returns **the same array** when nothing changed, so the caller skips the write and the persist.
  - **`cacheOfStep(at, usage, prev)`:**
    1. Both `ephemeral_1h_input_tokens > 0` and `ephemeral_5m_input_tokens > 0`: `5m` (the shorter).
    2. Only the 1h part `> 0`: `1h`. Only the 5m part `> 0`: `5m`.
    3. Otherwise, if `cache_creation_input_tokens > 0`: `undefined`. It wrote, but named no lifetime, so the mod does not guess, even though `/cost` prices it as 5m.
    4. Otherwise, if `cache_read_input_tokens > 0` and `prev`: `{ at, ttl: prev.ttl }`. A read renews the last write's lifetime, as F1 says.
    5. Otherwise `undefined`.
- **D4. Formatting (pure, in V).**
  - **`cacheCell(row, now)`** gives `{ text, color: 'success' | 'error' } | undefined`:
    - It returns `undefined` with no mark, and for a `replaced` row: that agent was stopped and never runs again, so its countdown is noise.
    - `left = min(at + TTL_MS[ttl] - now, TTL_MS[ttl])`. The min clamps a clock skew where `at > now`.
    - `left <= 0`: `-/<ttl>`, `error`. `left < 60_000`: `<1m/<ttl>`, `success`. Otherwise `${Math.floor(left / 60_000)}m/<ttl>`, `success`.
    - A request answered this very millisecond reads `60m/1h`, and seconds later `59m/1h`.
  - **`CACHE_W = 6`:** the widest text is `60m/1h` or `<1m/5m`.
  - **Terminal placement.** The cell sits right after the token count, as `padStart(CACHE_W) + ' '` (7 columns). The column exists only when some drawn row has a `cacheCell`: `CACHE = 7` then, else 0. With the column present, a row without a cell gets 7 spaces, so the columns line up. `width` subtracts `CACHE`, and the axis line's lead becomes `NAME + 7 + CACHE + MODEL`.
  - **Desktop placement.** A Text `{text} ` with `color` sits right after the tokens Text, inside the `agent:<id>` Button. With no cell, nothing is drawn.
  - Non-live rows keep the red/green colour: a `done` agent can be woken by a message, and its cache state matters then.
- **D5. Redraw tick.**
  - `CACHE_TICK_MS = 15_000` (V). In the `session.start` hook, next to the `sync` timer: `$.clock.every(CACHE_TICK_MS, () => void cacheTick($))`.
  - `cacheTick` (top-level in R, try/catch) reads the rows. If `cacheTicking(rows, now, CACHE_TICK_MS)` is true, it calls `$.ui.invalidate('ui.render')`.
  - `cacheTicking` (V) is true when some non-`replaced` row has a mark with `now < at + TTL_MS[ttl] + tickMs`: warm, or lapsed less than one tick ago, so the tick that shows `-/5m` red is drawn.
  - With no warm cache it does nothing, so an idle session pays one atom read per 15 s.
  - Why 15 s rather than 60 s: the cell rounds down to whole minutes, and a 60 s tick out of phase with `at` would leave it up to a minute stale. 15 s bounds that at 15 s, for one pane redraw per tick.
  - `ui.render` invalidates every render hook of the mod (Pane, tool pane, AbovePrompt). All three are cheap reads.
  - The invalidate is no send, so timers-never-send holds.
- **D6. Types for two engines (F4).**
  - C declares local structural types:
    - `export type CacheTtl = '5m' | '1h'`
    - `export type RequestCache = { at: number; cacheTtl?: CacheTtl }`, a subset of `AgentRequest`
    - `StepUsage` = C's `Usage` plus optional `ephemeral_5m_input_tokens?` and `ephemeral_1h_input_tokens?`
  - R reads the list as `(info as { lastRequest?: RequestCache }).lastRequest`, and in `sync` passes `listedAgents as readonly { id: string; lastRequest?: RequestCache }[]`.
  - Both casts compile against T at 2.1.312 (no such field) and at 2.1.340 (`AgentRequest` is assignable to `RequestCache`). `res.usage` passes to `StepUsage` without a cast, since the extra fields are optional.
  - **The generated types file is not edited** (git-ignored, engine-written).
  - TY gets `CacheMark` and `AgentRow.cache` only. TY is the plugin's published contract, and `CacheMark` is what rows carry.
- **D7. Scope left out:**
  - `/orch roster` and `roster.md`: no cache column.
  - The Timeline view.
  - `detail.ts`.
  - The status line (`persist`'s `$.ui.status`).

## Order and file scopes

| Task | Files | Runs |
| --- | --- | --- |
| 6a | `hooks/core.ts`, `hooks/core.test.ts`, `hooks/view.ts`, `hooks/view.test.ts`, `types/index.d.ts` | **now**, in parallel with handover Task 3 (touches no R/RT) |
| 6b | `hooks/register.tsx` (the `turn.step` hook's `ran`/`update` lines; `sync`; `session.start`'s timer lines; one new top-level `noteRequest` and one `cacheTick`; the two Pane trees' row and width lines; imports), `hooks/register.test.ts` (world fields at the top; one new describe appended at the end) | **after handover Task 3** is committed (shares R and RT); needs 6a's exports |
| 6c | `README.md`, `skills/orchestrated-run/SKILL.md` | after 6b is green (describes what shipped); TDD-exempt |

6c may run in parallel with 6b if the orchestrator prefers. Its text is fixed below and does not depend on 6b's details.

---

### Task 6a: pure parts: marks, formatting, tick test, types (core.ts, view.ts, types)

**Design.**

- **TY.** Add after `Sample` (TY:2):
  ```ts
  /** A prompt cache's lifetime as the pane counts it down: when the request that set it was sent (`$.clock.now()` ms), and how long it lives. */
  export type CacheMark = { at: number; ttl: '5m' | '1h' }
  ```
  On `AgentRow`, after `effort` (TY:96-97):
  ```ts
  /**
   * Its prompt cache as of its last request: a subagent's from the engine's `lastRequest`, main's from its step's usage.
   * Absent when that request named no lifetime, or none was seen: the pane then shows nothing.
   */
  cache?: CacheMark
  ```
- **C.** Import `CacheMark` in the type import (C:1). Add after `contextOf` (C:16-17):
  ```ts
  export type CacheTtl = '5m' | '1h'
  /** The part of the engine's AgentRequest (2.1.340's `AgentInfo.lastRequest`) the cache column reads; older engines list none. */
  export type RequestCache = { at: number; cacheTtl?: CacheTtl }
  /** A step's usage with the cache-write split by lifetime, which newer engines report. */
  export type StepUsage = Usage & { ephemeral_5m_input_tokens?: number; ephemeral_1h_input_tokens?: number }
  export const TTL_MS: Record<CacheTtl, number> = { '5m': 300_000, '1h': 3_600_000 }
  export const cacheOfRequest = (req: RequestCache | undefined): CacheMark | undefined => …   // D3
  export const cacheOfStep = (at: number, u: StepUsage, prev?: CacheMark): CacheMark | undefined => …   // D3, rules 1-5 in order
  export const applyRequests = (rows: AgentRow[], listed: readonly { id: string; lastRequest?: RequestCache }[]): AgentRow[] => …   // D3; same array when unchanged
  ```
  `applyRequests` compares the old and new marks by `at` and `ttl`. It returns `rows` itself when no row's mark differs, and otherwise a new array whose unchanged rows keep their identity.
- **V.** Import `TTL_MS` and `CacheMark` types (V:3-4). Add near `modelLabel` (V:106):
  ```ts
  /** The cache cell's widest text: `60m/1h`, `<1m/5m`. */
  export const CACHE_W = 6
  /** How often the pane is redrawn while a cache countdown moves. */
  export const CACHE_TICK_MS = 15_000
  export const cacheCell = (row: Pick<AgentRow, 'cache' | 'status'>, now: number): { text: string; color: 'success' | 'error' } | undefined => …   // D4
  export const cacheTicking = (rows: readonly Pick<AgentRow, 'cache' | 'status'>[], now: number, tickMs: number): boolean => …   // D5
  ```

**Failing tests first.** Import the new names in the test files' import lists (CT:3-20, VT:3-20).

CT, a new `describe('prompt cache marks')` appended at the end:

1. `cacheOfRequest`:
   - `{ at: 5, cacheTtl: '1h' }` gives `{ at: 5, ttl: '1h' }`.
   - `{ at: 5 }` gives `undefined`.
   - `undefined` gives `undefined`.
2. `cacheOfStep` with `at = 100`:
   - **1h write only:** `{ cache_creation_input_tokens: 50, ephemeral_1h_input_tokens: 50, ephemeral_5m_input_tokens: 0 }` gives `{ at: 100, ttl: '1h' }`.
   - **5m write only:** gives `5m`.
   - **Both > 0:** gives `5m`.
   - **Write with no lifetime named:** `{ cache_creation_input_tokens: 50 }` with no `ephemeral_*` fields and `prev = { at: 1, ttl: '1h' }` gives `undefined`.
   - **Read only, with `prev`:** `{ cache_read_input_tokens: 900, cache_creation_input_tokens: 0 }`, `prev = { at: 1, ttl: '1h' }`, gives `{ at: 100, ttl: '1h' }`.
   - **Read only, no `prev`:** gives `undefined`.
   - **Split present but both 0, read > 0:** `prev` 5m gives `{ at: 100, ttl: '5m' }`.
   - **Nothing read or written:** `{ input_tokens: 10 }` gives `undefined`.
3. `applyRequests`:
   - A listed agent with `lastRequest { at: 7, cacheTtl: '5m' }` gets `cache { at: 7, ttl: '5m' }`.
   - A listed agent whose `lastRequest` has no `cacheTtl` loses an earlier mark.
   - A listed agent with no `lastRequest`, and an unlisted one, keep their marks.
   - `main` is never touched, even if listed.
   - With nothing changed, the result is `toBe(rows)`, the same array.

VT, a new `describe('cache cell')` appended at the end, with `const row = (cache?: CacheMark, status: AgentStatus = 'running') => ({ cache, status })`:

1. **No mark:** gives `undefined`. A `replaced` row with a warm mark also gives `undefined`.
2. **1h mark:**
   - `at = now`: `{ text: '60m/1h', color: 'success' }`.
   - `at = now - (24 * 60_000 + 30_000)`: `35m/1h` (35.5 min left, rounded down).
3. **5m mark:**
   - 3 min left: `3m/5m`.
   - Exactly 60 s left: `1m/5m`.
   - 59 s left: `<1m/5m`, `success`.
   - 1 ms left: `<1m/5m`.
4. **Lapsed:** 0 ms left gives `{ text: '-/5m', color: 'error' }`. Two hours past gives `-/1h`, `error`.
5. **Clock skew:** `at = now + 10_000` on 5m gives `5m/5m`.
6. **Every text fits:** `text.length <= CACHE_W`, checked for each case above.
7. `cacheTicking(rows, now, 15_000)`:
   - `[]` gives false.
   - A row with no mark gives false.
   - A warm mark gives true.
   - A mark lapsed 10 s ago gives true.
   - A mark lapsed 15 s ago gives false.
   - A warm mark on a `replaced` row only gives false.

Run `claude plugin test .`. The new tests fail (exports missing), then pass once implemented.

**Acceptance:**

- CT and VT green. Gates green.
- `claude plugin validate .` lists no new state key.
- `git diff --stat` shows only the five 6a files.

---

### Task 6b: wiring and rendering (register.tsx)

**Design.** Import `applyRequests`, `cacheOfRequest`, `cacheOfStep`, `type RequestCache` from `./core`, and `CACHE_TICK_MS`, `CACHE_W`, `cacheCell`, `cacheTicking` from `./view`.

1. **New top-level `noteRequest($, id)`**, placed beside `registeredName`. It never throws:
   ```ts
   /** A subagent's cache mark from the engine's lastRequest, read off the step's path. Never throws. */
   async function noteRequest($: $, id: string) {
     try {
       const info = (await $.agent.list()).find(a => a.id === id)
       const req = info && (info as { lastRequest?: RequestCache }).lastRequest
       if (!req) return
       const rows = await read($, agentsAtom)
       const next = applyRequests(rows, [{ id, lastRequest: req }])
       if (next === rows) return
       await update($, agentsAtom, l => applyRequests(l, [{ id, lastRequest: req }]))
       await persist($)
     } catch {
       // the mark stays as it was; the next sync tries again
     }
   }
   ```
2. **`turn.step` hook.**
   - Change the patch in the existing `update` (the one that calls `recordStep`, right after `const ran = …`) to `patch(recordStep(…), id, id === 'main' ? { ...ran, cache: cacheOfStep(stepStart, res.usage, before?.cache) } : ran)`.
   - `before` is already read above it, and `res.usage` is non-null there.
   - After that `update` (before the `stamp` try), add `if (id !== 'main') void noteRequest($, id)`.
   - Touch nothing in the threshold block.
3. **`sync`.** After its status loop and before `if (changed) await persist($)`, add:
   ```ts
   const requests = listedAgents as readonly { id: string; lastRequest?: RequestCache }[]
   await update($, agentsAtom, l => {
     const marked = applyRequests(l, requests)
     if (marked !== l) changed = true
     return marked
   })
   ```
4. **New top-level `cacheTick($)`:**
   ```ts
   /** Redraws the mod's surfaces while a cache countdown moves. Never throws. */
   async function cacheTick($: $) {
     try {
       if (cacheTicking(await read($, agentsAtom), await $.clock.now(), CACHE_TICK_MS)) $.ui.invalidate('ui.render')
     } catch {
       // the next tick tries again
     }
   }
   ```
   In the `session.start` hook, right after `$.clock.every(SYNC_MS, () => void sync($))`, add `$.clock.every(CACHE_TICK_MS, () => void cacheTick($))`.
5. **Desktop row.**
   - In the `orderRows(visible).flatMap` of the desktop tree, compute `const cache = cacheCell(row, now)`.
   - Right after the tokens `<Text color={tone[level(row.tokens, ceiling)]}>…</Text>`, insert `{cache && <Text color={cache.color}>{cache.text} </Text>}`.
6. **Terminal rows.**
   - After `const ordered = orderRows(visible)`, add `const CACHE = ordered.some(({ row }) => cacheCell(row, now)) ? CACHE_W + 1 : 0`.
   - The terminal `width` line uses `ordered` before it is declared. Move the `width` line below `ordered`, or compute `CACHE` from `orderRows(visible)` above it. Either way, `width = Math.max(8, cols - NAME - 7 - 14 - MODEL - CACHE)`.
   - In each row, right after the tokens Text (`fmtTokens(row.tokens).padStart(6)`), add:
     ```tsx
     {CACHE > 0 && (() => { const c = cacheCell(row, now); return <Text color={c?.color}>{(c?.text ?? '').padStart(CACHE_W)} </Text> })()}
     ```
     Or compute `c` above the `return [`. The timeline stays the row's second-to-last child.
   - The axis line becomes `' '.repeat(NAME + 7 + CACHE + MODEL)`.

**Failing tests first (RT).**

World changes at the top of RT:

- `agents`' element type gains `lastRequest?: { at: number; model: string; cacheTtl?: '5m' | '1h' }`.
- A new field `usageCache: undefined as undefined | { e5: number; e1: number; creation?: number; read?: number }`. When set, the world's `turn.step` usage spreads:
  - `ephemeral_5m_input_tokens: e5`
  - `ephemeral_1h_input_tokens: e1`
  - `cache_creation_input_tokens: creation ?? e5 + e1`
  - `cache_read_input_tokens: read ?? tokens - 10 - (creation ?? e5 + e1)`

  With it `undefined`, the usage is exactly as today.
- `invalidates: [] as string[]`, with `on('ui.invalidate', ($, e) => { w.invalidates.push(e.event); return { value: undefined } })`.

A new `describe('prompt cache column')` appended at the end. It has its own `walk`, `own` and `textOf`, a `rowText(ui, surface, id)` as in `model and status`, and `cacheText(ui, surface, id)`:

- Desktop: the `agent:<id>` Button's text matched against `/(\d+m|<1m|-)\/(5m|1h)/`.
- Terminal: the `Text` in the row Box keyed `id` whose `own()` trims to that pattern. It returns `{ text, color }` or `undefined`.

Tests 1 to 8 loop over `['terminal', 'desktop'] as const`:

The mock clock moves only when a test advances it. So every `at` below is `const t = await $.clock.now()`, read just before the step, and a pane mounted with no advance since the step shows the full lifetime.

1. **Main shows its derived countdown.**
   - `start`, set `w.usageCache = { e5: 0, e1: 2000 }`, read `t`, then `step($)` (main).
   - `row(w, 'main')!.cache` equals `{ at: t, ttl: '1h' }`.
   - `w.clock.advance(24 * 60_000 + 30_000)`, then mount. Main's cell is `35m/1h`, coloured `success`.
2. **Main lapses red.** As in test 1, then advance 61 min and mount: `-/1h`, coloured `error`.
3. **A read-only step renews the mark.**
   - Main writes 5m (`{ e5: 2000, e1: 0 }`), then advance 4 min.
   - `usageCache = { e5: 0, e1: 0, creation: 0 }`, then step main. The mark's `at` is now the later time, and its `ttl` is `5m`.
   - Mount with no further advance: `5m/5m`. Without the renewal it would read `1m/5m`.
4. **A subagent takes the engine's lastRequest after its step.**
   - `running`-like setup: spawn `impl-1`. Set `w.agents = [{ id: 'agent1', lastRequest: { at: t, model: 'm', cacheTtl: '5m' } }]`, then `step($, 'agent1')`, then `w.clock.settle()`.
   - `row(w, 'agent1')!.cache` equals `{ at: t, ttl: '5m' }`.
   - Advance 2 min and mount: `3m/5m`, `success`.
5. **Sync refreshes a subagent's mark with no step.**
   - Spawn and step agent1 with `w.agents` listing no `lastRequest`. There is no cell.
   - Set `lastRequest { at: <clock now>, cacheTtl: '1h' }`, advance 30 s (one sync), and mount. The cell shows `59m/1h`.
6. **No lifetime, no cell, and it clears.**
   - agent1 with `lastRequest { at, model }` and no `cacheTtl`: no cache text on the row, and on desktop the row text has no `/5m` or `/1h`.
   - Then with a mark set (as in test 4) and a later `lastRequest` without `cacheTtl` after a sync: the mark is gone (`row(w,'agent1')!.cache` undefined).
7. **Terminal only: alignment.**
   - Main has a mark (test 1's setup) and agent1 has none. Mount the terminal at 100 columns.
   - agent1's row Box still has a 7-column blank cell after the tokens: the child after the tokens Text has `own()` of 7 spaces.
   - Its timeline (`kids[kids.length - 2]`) has length `Math.max(8, 100 - NAME - 7 - 14 - 17 - 7)`.
   - With no marks anywhere (no `usageCache`), the existing 17-column test still passes, so the column is absent.
8. **The countdown moves on a remount.** Main 5m mark, mount with no advance: `5m/5m`. Unmount, advance 2 min, remount: `3m/5m`.
9. (once, no surface loop) **The tick invalidates only while a countdown moves.**
   - With no marks, `advance(60_000)`: `w.invalidates` is `[]`.
   - Main 5m mark, then `advance(CACHE_TICK_MS)`: `w.invalidates` contains `'ui.render'`.
   - Advance past the lapse plus one tick (6 min), then clear `w.invalidates` and `advance(60_000)`: it stays `[]`.
10. (once) **Hooks never throw.**
    - Spawn agent1, then make `w.holdList` a rejected promise (with `.catch(() => undefined)` attached, as RT:6559-6561 does).
    - `step($, 'agent1')` resolves, and `w.clock.settle()` resolves. The row's `steps` went up and `cache` stays undefined.
    - Reset `w.holdList = undefined`.

Watch each fail first: no `cache` field, no cell, no invalidate. Then implement.

**Acceptance:**

- RT green, with the previous count plus the new tests. tsc exit 0 against the current 2.1.312 types file.
- `grep -n 'session.send' hooks/register.tsx` and `grep -n 'agent.spawn(' hooks/register.tsx` are unchanged.
- `grep -n 'invalidate' hooks/register.tsx` shows only `cacheTick`.
- `git diff --stat` shows only R and RT.

---

### Task 6c: docs (README.md, SKILL.md)

TDD-exempt content.

- **README, terminal list** (README:45-53). After the `each row's model and effort…` bullet (README:49), add:
  > - each row's prompt cache, as time left over its lifetime: `35m/1h`, `3m/5m`, `<1m/5m` under a minute, green while warm; `-/5m` or `-/1h` in red once it has lapsed. A subagent's comes from the engine's record of its last request (Claude Code 2.1.340 has it; older engines show none for subagents), main's from its last step's cache writes. A row whose last request named no cache lifetime shows nothing. The pane redraws every 15 seconds while a countdown runs
- **README, desktop list** (README:57). Change "…model and effort (such as `Sonnet 5.5 med`), context, and a status emoji…" to "…model and effort (such as `Sonnet 5.5 med`), context, prompt cache left (such as `35m/1h`, red `-/5m` once lapsed; as in the terminal), and a status emoji…".
- **SKILL.md** (SKILL:82). In `/orch opens the pane (agent tree with each agent's model, effort and coloured status, …`, change "model, effort and coloured status" to "model, effort, prompt cache left (`35m/1h`; red `-/5m` once lapsed, so a resume will re-read the whole context) and coloured status".

**Acceptance:**

- Only those three spots change.
- No session link anywhere.
- `claude plugin validate .` passes.
