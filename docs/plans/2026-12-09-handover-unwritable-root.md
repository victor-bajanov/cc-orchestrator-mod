# Handover with an unwritable run root: reported note paths, no HANDOVER after a failed handover, hand-started replacements linked

Date: 2026-12-09 · Branch: `fix-handover-unwritable-root` · Mod version now: 0.3.17 → **0.3.18** (Task 5, by the orchestrator) · Found live: another project, main checkout owned by another session, agents in git worktrees

## Goal

In the field run the main checkout was off limits: another session had uncommitted work there, briefs said "never touch" it, and the permission system denied agents' writes to it. Agents worked in git worktrees. The mod asks for every handover note under the session root's `.orchestrator/<run>/handover/` (in the main checkout), so an agent past its threshold could not write its note, and the run looped. A worktree agent whose main checkout was writable handed over fine.

1. **Reported note path.** The HANDOVER message and the injected clause tell the agent: if you cannot write the note at the given path, write it anywhere you can (e.g. your worktree) and give its absolute path in your final message. At the agent's end, the mod takes the first path it named that exists and is not empty, respawns from it, and records it in the roster and state.
2. **No HANDOVER after a failed handover.** An agent that ended without a note is marked `done`. When a message (typically a child's report) wakes it, it is still past the threshold, so the mod hands it over again, and again. No automatic HANDOVER (tool-result injection or idle message) goes to an agent whose handover already failed, or whose respawn failed.
3. **Hand-started replacements are linked.** Today only a `respawn-failed` row whose exact `notePath` is in the prompt is linked. A replacement the parent starts for a `done` agent is never linked, so children's reports keep going to (and waking) the old agent. Link on any of the old agent's note paths, for any row whose handover did not end in a replacement.
4. **Docs.** SKILL.md and README: set `runRoot` to a writable folder when the main checkout isn't writable; briefs that bar the main checkout must exempt `.orchestrator/` (or `runRoot`); describe the reported-path fallback.

## Baseline (run 2026-12-09 on `b7501c5`, branch `fix-handover-unwritable-root`, clean)

| gate | result |
| --- | --- |
| `claude plugin test .` | **689 pass, 0 fail, 5 files** |
| `npx -p typescript@5.6.3 tsc -p .` | exit 0 |
| `claude plugin validate .` | `✔ Validation passed` |

**Known flake:** `engine-assigned names > a renamed agent is told its registered name once, at the next turn end` (RT:5734) failed once in 4 runs of an unchanged copy, then passed twice. It is timing-dependent and unrelated to this plan. If it fails, re-run once before investigating.

## Global invariants (every task)

- **TDD always, no exceptions.** Write the failing test first, run `claude plugin test .`, and watch it fail for the expected reason. Then implement until it passes. Pass this rule on to any sub-agent. Only README/SKILL text and the version bump are exempt.
- **Commits and PRs:** never put a Claude session link (`https://claude.ai/code/session_…`) or a `Claude-Session:` trailer in a commit message, PR description or PR comment. Keep `Co-Authored-By` and "Generated with Claude Code". Implementers never stage or commit: the orchestrator alone commits. Python scripts, if any, use a PEP 723 block and `uv run` (no heredocs).
- **Don't break existing tests.** Rewrite only the tests this plan names.
- **Hooks never throw.** Guard with try/catch and fall through (`return next(e)` or a harmless default). Press closures never reject unhandled.
- **Carried over:**
  - `$` is passed only to top-level functions in `register.tsx`.
  - No state is written while drawing, and the render never awaits `$.session.messages`.
  - Every `$.state` key is declared in `PluginState` (TY:155-185). Existing keys stay. **No new `$.state` key** in this plan: the two new fields live on `AgentRow`, which `state.json` already carries.
  - Every mod send goes through `sendOwn`: `grep -n 'session.send' hooks/register.tsx` shows only the line inside it (R:899).
  - Every mod spawn and stop goes through `callOwn`: `grep -n 'agent.spawn(' hooks/register.tsx` shows only the call inside `respawn` (R:1095).
  - Timers never send; cross-agent sends and spawns are queued (`enqueue`) and drained from the drain-only `turn.complete` registration (R:2281-2287) or `/orch`.
- **Gates after every task:** `claude plugin test .` (count = previous + new, 0 fail), `npx -p typescript@5.6.3 tsc -p .` (exit 0), `claude plugin validate .` (passes).

## Facts (sources)

**T** is `.claude-plugin/types/claude-code/index.d.ts`. **R** `hooks/register.tsx` (2,889 lines), **RT** `hooks/register.test.ts` (6,588), **C** `hooks/core.ts`, **CT** `hooks/core.test.ts`, **V** `hooks/view.ts`, **VT** `hooks/view.test.ts`, **TY** `types/index.d.ts`. All line numbers are at `b7501c5`.

### Where notes go and how they are found

- **F1. Run folder.** `runDir` (R:289-298) is `cfg.runRoot || \`${await $.session.root()}/.orchestrator\``, plus `/<run id>`. `cfg.runRoot` comes from `options.runRoot`, with trailing slashes cut (R:1939), and nothing else: no `~` expansion. `excludeFromGit` (R:301-309) only acts when `runRoot` is empty. The session root is the main checkout, wherever the agents work.
- **F2. Asked path.** `notePathFor(runDir, r, attempt)` = `${runDir}/handover/${slug(name) | 'agent'}-${r.id}-${attempt}.md` (C:175-176). `startHandover` (R:797-828) sets `{ status: 'handing-over', notePath, handoverAt, handovers: attempt, handoverVia: undefined }` (R:817-819). It sends a message when the row is idle (R:820); otherwise the HANDOVER rides on the next tool result (R:822).
- **F3. The text agents read.**
  - `HANDOVER_CLAUSE` (C:180-187) is appended to every spawn prompt when `injectClause` is on (R:2010).
  - `handoverMessage(notePath, isRespawned)` (C:189-195) is the HANDOVER itself, attached to a tool result (R:2209-2214) or sent as a message (R:837, R:859).
  - Neither offers any way out when the path can't be written.
  - `isOwnCall` compares prompts against `prompt + HANDOVER_CLAUSE` by the constant (R:201), and RT imports the constant (RT:7, RT:4954, RT:4982), so changing the clause text changes no test.
- **F4. The note is looked for in exactly one place**: `onAgentEnd` (R:1456-1493), at R:1466-1482:
  ```ts
  if (r.status === 'handing-over' || r.status === 'stalled') {
    if (r.notePath && (await $.fs.exists(r.notePath))) { …'replaced'…; enqueue respawn with row {...r, status:'replaced'} }
    else if (r.status === 'handing-over' && r.handoverVia !== 'message') { await sendHandover($, id, 'ended before seeing it', true); return }
    else { …{ status: 'done', ...DISARMED }…; warn `${label(r)} ended without writing its handover note` }
  }
  ```
  `r` is read at R:1457, before R:1462 clears `report`, so `r.report` is still this run's. `answer` is `turn.complete`'s `e.answer` (R:2308).
- **F5. What an agent says, as the mod sees it.**
  - Its final text: `answer` (F4).
  - Its tool calls: the `tool.call` hook (R:2144-2228) sees every SendMessage and SubagentHandback. `argsOf(call)` gives their `message` / `report` (R:1151-1155, used so at R:1219).
  - `noteReport` (R:1202-1231) keeps `report.text` only for a report to the parent, or for a SubagentHandback when no report was kept yet (R:1222). A handback after an earlier report that run is therefore not kept, so `report.text` alone is not a reliable "last report".
- **F6. `respawn`** (R:1082-1146) builds `replacementPrompt(brief, old.notePath)` (R:1087, C:203-204) and tells the parent `note at ${old.notePath}` (R:1140). `respawnFailed` (R:1000-1040) sets `{ status: 'respawn-failed', ...DISARMED }` (R:1002). It writes the brief file at `briefPathFor(old.notePath)` (R:1004-1011, C:211), and its notice names `old.notePath` (R:1018). So once `notePath` holds the reported path, replacement, notice and brief file all follow it. The brief file would then land beside the agent's own file, perhaps in its worktree.
- **F7. Roster.** `persist` (R:383-407) writes `state.json` (whole rows) and `roster.md` = `rosterMarkdown(agents)` (C:267-276), whose `note` column prints `r.notePath ?? ''`. `/orch roster` prints the same (R:2349). **No pane code shows note paths**: `grep -n -i note hooks/view.ts hooks/timeline.ts hooks/detail.ts` has no hit about handover notes. Only the roster and `state.json` record them.

### Why HANDOVER repeats (goal 2)

- **F8. `recordStep` revives `done`.** It turns `idle`, `done` and `respawn-failed` into `running` and stamps `resumedAt` (C:51-55). `turn.step` calls it for every step (R:2106-2109).
- **F9. The threshold check after every step** (R:2116-2133):
  ```ts
  else if (tokens >= cfg.agentThreshold) {
    …
    if (r && r.replaces && startedAt >= cfg.agentThreshold * 0.5) { …noHandover… }
    else if (r && canHandOver(r)) { await startHandover($, id, `at … ≥ …`) }
  }
  ```
  `canHandOver` is `r.id !== 'main' && (running || idle)` (R:149, R:152). `noHandover` (TY:70-72) is consulted only for replacements (R:2120-2122). Nothing remembers that this agent's handover already failed.
- **F10. The resend after a tool-result HANDOVER.** R:1475 resends the HANDOVER as a message when `handoverVia !== 'message'`. That includes `'tool'`: an agent that read the HANDOVER in a tool result and ended without a note is sent a second HANDOVER anyway. The comment above it says the branch is for an agent that "finished before a tool result could carry the HANDOVER", which is `handoverVia === undefined` only.
- **F11. Reproduced** (scratch copy of `b7501c5`, RT world):
  1. `running`, then agent1 at 460k: `step`, `tool`. Its context holds the HANDOVER, `handoverVia: 'tool'`.
  2. `complete('cannot write the note')`, `settle`. A second HANDOVER is sent as a message (F10); the status stays `handing-over`.
  3. `complete` again. The status is `done` (R:1480).
  4. `step` (a message woke it). The row is `handing-over` again, with `notePath …/impl-1-agent1-2.md` (F8, F9).
  5. `tool`. A third HANDOVER rides on the result (R:2209-2213).

  In the field, the wake-ups came from children whose reports still went to the old agent (goal 3, F13-F14). That closed the loop.
- **F12. Every automatic HANDOVER passes through `startHandover`**, called by the threshold check (R:2131), the pane (R:2414) and `/orch handover` (R:2364). The tool-result attach (R:2209) and `deliverHandover` (R:851) both require `status === 'handing-over'`, which only `startHandover` sets (R:818). So gating the automatic call at R:2130 and the resend at R:1475 stops every automatic HANDOVER. The pane button shows only on `canHandOver` rows (R:2627); `/orch handover` filters on `canHandOver` (R:2356).

### Linking a replacement (goal 3)

- **F13. Today's manual link** is in the `agent.spawn` hook, after the new row is written (R:2052-2068):
  ```ts
  const gap = rows.find(r => r.status === 'respawn-failed' && r.notePath && e.prompt.includes(r.notePath)
    && (e.parentAgentId ?? 'main') === latest(rows, r.parentId ?? 'main'))
  if (gap) { patch gap {status:'replaced', replacedBy:id}, new {replaces: gap.id}, adoptChildren; log `takes over from its note`; void stopReplaced($, gap) }
  ```
  - A `done` row (handover failed, F4) is never linkable. Neither is a `stalled` row, a revived `running` one (F8), or a `replaced` row with `autoRespawn` off: that row has no `replacedBy`, and the agent's own reply asks the parent to spawn the replacement (C:194).
  - A spawn whose prompt names the asked path under another run root, or the path the agent itself chose, is not linked either.
- **F14. Once linked, routing already follows.**
  - `redirectTarget` (V:583-597) rewrites a SendMessage naming a `replaced` row that has a `replacedBy` (R:2172-2188).
  - `forwardTarget` sends a child's final answer to `latest(rows, parent)` (V:648-671, V:670). The re-parent by `adoptChildren` (C:172-173) puts the child under the replacement anyway.
  - `noteReport` counts a report to the parent's `latest` (R:1208), and check-ins resolve `latest` (R:1173, R:1405).
  - Prototype check: a `done` agent2 linked by hand to agent4 (`impl-2-2`). Its child's `SendMessage { to: 'impl-2' }` went to `impl-2-2`, with the redirect notice. Its child's final answer was forwarded to agent4, and `w.stops` was `['agent2']`.
- **F15. The guard on the spawner** stays: only the old agent's parent, or that parent's replacement, links. RT:5126 ("a spawn by another agent naming the note is not linked as the replacement") pins it.

### Prototype evidence

On a scratch copy, three changes were made together: F10's condition changed to `=== undefined`; `noHandover: true` was set at R:1480 and R:1002 and checked at R:2130; and the link at R:2054-2060 was widened as Task 3 specifies. The clause and message texts of Task 1 were changed too. With these, all 689 existing tests stayed green. No existing test is expected to need rewriting (see "Existing tests" below).

## Order and file scopes

| Task | Files | Runs |
| --- | --- | --- |
| 1 | `hooks/core.ts`, `hooks/core.test.ts`, `types/index.d.ts` | first; parallel with 4 |
| 2 | `hooks/register.tsx` (onAgentEnd R:1456-1493, respawnFailed R:1000-1040, startHandover R:797-828, turn.step R:2116-2133, tool.call R:2189-2223, one new top-level helper each for finding and capturing notes), `hooks/register.test.ts` (new describes appended at the end) | **after 1** |
| 3 | `hooks/register.tsx` (agent.spawn hook R:2052-2068 only), `hooks/register.test.ts` (one new describe appended at the end) | **after 2** (shares R and RT) |
| 4 | `skills/orchestrated-run/SKILL.md`, `README.md` | parallel with 1-3 (content, TDD-exempt) |
| 5 | `.claude-plugin/plugin.json` 0.3.17 → 0.3.18 | **the orchestrator**, after 1-4 are green; no implementer |

Tasks 2 and 3 are sequential because both edit R and RT. Task 2 also needs Task 1's exports. `view.ts` and `view.test.ts` are untouched: no pane code shows note paths (F7), and linking reuses `latest`/`redirectTarget`/`forwardTarget` unchanged (F14).

---

### Task 1: pure parts: path parsing, note matching, texts, roster, types (core.ts, types)

**Design.**

- **TY, `AgentRow`** (TY:38-99), after `notePath` (TY:54):
  ```ts
  /** The path the mod asked for, kept when the note was found at a path the agent reported instead (then in `notePath`). */
  askedNotePath?: string
  /** Absolute `.md` paths the agent named in a SendMessage or SubagentHandback since its handover started: candidates for its note. */
  reportedNotes?: string[]
  ```
  Reword `noHandover`'s doc (TY:71) to: "Never handed over again automatically: a replacement that started too full for another handover to help, or an agent whose handover failed (it ended without a note) or whose respawn failed. The pane and `/orch handover` still can."
- **C, after `notePathFor`** (C:176):
  ```ts
  /** The most note candidates kept or tried for one agent. */
  export const NOTES_MAX = 10

  /** An absolute `.md` path in free text: not after a word, dot, slash, `~` or `-`; no spaces, quotes or brackets; not `.md.bak`. */
  const NOTE_PATH = /(?<![\w./~-])\/[^\s`'"<>()[\]{}|]*?\.md(?![\w/-]|\.\w)/gi

  /**
   * The absolute `.md` paths the texts name, as note candidates: in the order of the texts, then of appearance,
   * those containing `handover` (any case) first; leading slashes collapsed to one (`file:///a.md` gives `/a.md`);
   * each once; `exclude`d ones and `.brief.md` files left out; at most NOTES_MAX. Relative paths are not taken.
   */
  export const reportedNotePaths = (texts: readonly (string | undefined)[], exclude: readonly string[] = []): string[]
  ```
  Implementation: `matchAll(NOTE_PATH)` over each string text; `p.replace(/^\/{2,}/, '/')`; skip anything in `exclude`, anything already seen, and anything ending `.brief.md` (case-insensitive). Then stable-partition by `/handover/i` and slice to `NOTES_MAX`. Pure, never throws (non-strings are skipped).
  ```ts
  /**
   * Whether a spawn prompt names one of this agent's handover notes: its note (`notePath`), the path it was asked
   * for (`askedNotePath`), or any path the mod's own naming gives it, `…/handover/<slug>-<id>-<n>.md`, under any run root.
   */
  export const namesNoteOf = (prompt: string, r: Pick<AgentRow, 'id' | 'notePath' | 'askedNotePath'>): boolean
  ```
  Implementation: `includes` for the two fields when set. Otherwise test ``new RegExp(`/handover/[^\\s/]*-${escapeRegExp(r.id)}-\\d+\\.md`)``, where `escapeRegExp = (s: string) => s.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')`. `-<id>-<n>.md` cannot match a longer id (`-agent12-1.md` for `agent1`), since the id must be followed by `-`.
  ```ts
  /**
   * A row a hand-started spawn may replace: a subagent asked to hand over (`handovers` ≥ 1) whose handover ended in no
   * replacement: no `replacedBy`, and not `replaced` while the mod's own respawn may still be on its way (autoRespawn on).
   */
  export const awaitsReplacement = (r: AgentRow, autoRespawn: boolean): boolean =>
    r.id !== 'main' && r.replacedBy === undefined && (r.handovers ?? 0) >= 1 && (r.status !== 'replaced' || !autoRespawn)
  ```
- **C, texts.**
  - `HANDOVER_CLAUSE` (C:180-187): append two lines after `'child agent you started with its name, id and state), reply with the path, and end.'`:
    ```ts
    'If you cannot write to that path, write the note anywhere you can (e.g. your worktree) and give its',
    'absolute path (no spaces) in your final message instead.',
    ```
  - `handoverMessage` (C:189-195): between the first sentence and the reply sentence, insert one sentence:
    ``If you cannot write there (a permission denial, or your brief bars that folder), write it anywhere you can (e.g. your worktree) and put that absolute path (no spaces) in your final reply in place of ${notePath}.``
    Both reply variants stay word for word as they are.
- **C, roster** (C:273): the note cell becomes `${r.notePath ?? ''}${r.askedNotePath ? ' (reported)' : ''}`.

**Failing tests first (CT).**

- `describe('reportedNotePaths')`:
  1. `finds absolute .md paths, handover ones first`. The input is ``['HANDED OVER: note at /wt/a/notes.md. See `/wt/reports/P1-x.md` and [h](/wt/HANDOVER-1.md), /x/y.md.bak, rel/z.md, /a b.md, "/q/r.MD"']``. Expect exactly `['/wt/HANDOVER-1.md', '/wt/a/notes.md', '/wt/reports/P1-x.md', '/q/r.MD']`. (This regex was run on this input in the scratch copy, with the leading-slash collapse added in the next test.)
  2. `collapses leading slashes, skips excluded paths and brief files`:
     - `reportedNotePaths(['file:///f/g.md /n.md /r/h/x-1.brief.md'], ['/n.md'])` is `['/f/g.md']`.
  3. `reads the texts in order, skips non-strings, takes each path once, at most NOTES_MAX`:
     - `reportedNotePaths([undefined, '/b.md /a.md', '/a.md'])` is `['/b.md', '/a.md']`;
     - 12 distinct paths give 10.
- `describe('namesNoteOf')`, with `r = { id: 'agent1', notePath: '/wt/h.md', askedNotePath: '/r/S1/handover/impl-1-agent1-1.md' }`:
  1. `the note and the asked path`: prompts containing `/wt/h.md` or the asked path are true.
  2. `any run root by the mod's naming`: `'Start from /other/run/handover/impl-1-agent1-2.md'` is true for `{ id: 'agent1' }` with no paths. `'…/handover/impl-1-agent12-1.md'` is false. `'/r/S1/handover/impl-1-agent1-1.txt'` is false.
  3. `unrelated prompts`: `'P2'` is false.
- `describe('awaitsReplacement')`: true for `done`, `respawn-failed`, `stalled`, `running` with `handovers: 1`. False for `handovers` 0 or absent, for `replacedBy` set, and for `main`. `replaced` without `replacedBy` is false with `autoRespawn` true, and true with it false.
- `describe('handoverMessage')`, a new test:
  - `offers a fallback when the path cannot be written`: for both `true` and `false`, it contains `anywhere you can`, `absolute path` and `/n.md`.
  - The existing CT:291-301 assertions stay as they are.
- `describe('prompts')`, two new tests:
  - `the clause offers the fallback too`: `HANDOVER_CLAUSE` contains `If you cannot write to that path` and `absolute path`.
  - `the roster marks a reported note`: `rosterMarkdown([row({ id: 'a', notePath: '/wt/h.md', askedNotePath: '/r/h/a-1.md' }), row({ id: 'b', notePath: '/n.md' })])` contains `| /wt/h.md (reported) |` and `| /n.md |`.

**Acceptance:** CT green; gates green; `claude plugin validate .` lists no new state key.

---

### Task 2: the state machine: a reported note is taken, and a failed handover is never automatically repeated (register.tsx)

**Design.**

- **Imports** from `./core`: `reportedNotePaths`, `NOTES_MAX`.
- **Capture what the agent says while handing over.** A new top-level helper:
  ```ts
  /**
   * While an agent is handing over (or stalled), keeps the absolute .md paths its SendMessage or SubagentHandback names,
   * as candidates for its note (its final reply is read at its end). Never throws; never touches the call's result.
   */
  async function noteReportedPaths($: $, agentId: string, tool: string, args: Record<string, unknown>) {
    try {
      if (tool !== 'SendMessage' && tool !== 'SubagentHandback') return
      const r = (await read($, agentsAtom)).find(a => a.id === agentId)
      if (r?.status !== 'handing-over' && r?.status !== 'stalled') return
      const found = reportedNotePaths([String(args.message ?? args.report ?? '')])
      if (found.length === 0) return
      const kept = [...(r.reportedNotes ?? []), ...found.filter(p => !(r.reportedNotes ?? []).includes(p))].slice(-NOTES_MAX)
      await update($, agentsAtom, l => patch(l, agentId, { reportedNotes: kept }))
      await persist($)
    } catch (err) {
      $.ui.log(`orchestrator: reported note path not kept: ${String(err)}`)
    }
  }
  ```
  Call it in the `tool.call` hook right after `const res = await next(call)` (R:2189), before the deny branch, so a refused handback still counts: `if (e.agentId !== undefined) await noteReportedPaths($, e.agentId, e.tool, argsOf(call))`.
- **`startHandover`** (R:818): add `reportedNotes: undefined` to the patch, so each attempt starts with no candidates.
- **Find the note.** A new top-level helper, beside `onAgentEnd`:
  ```ts
  /**
   * A handing-over agent's note: the asked path when it exists (as before); else the first path it named, in its final
   * reply, then its messages since the HANDOVER (`reportedNotePaths`), that exists and is not empty (read and trimmed).
   * Never another agent's note (`notePath`/`askedNotePath` of any other row) nor the asked path itself. Undefined when none. Never throws.
   */
  async function handoverNote($: $, r: AgentRow, answer: string): Promise<string | undefined>
  ```
  - Each candidate's `exists`/`read` is in its own try: an unreadable path (a directory, say) is skipped.
  - The other rows' paths are excluded: otherwise a replacement that mentions its predecessor's note would be "handed over" from that stale note.
- **`onAgentEnd`** (R:1466-1482) becomes:
  ```ts
  if (r.status === 'handing-over' || r.status === 'stalled') {
    const note = await handoverNote($, r, answer)
    if (note) {
      const moved = note !== r.notePath ? { notePath: note, askedNotePath: r.notePath } : {}
      await update($, agentsAtom, l => patch(l, id, { status: 'replaced', ...moved, ...DISARMED }))
      await log($, moved.notePath ? `${label(r)} handed over (${note}; reported, ${r.notePath} not written)` : `${label(r)} handed over (${r.notePath})`)
      if (cfg.autoRespawn) {
        await enqueue($, { kind: 'respawn', agentId: id, text: '', what: `${label(r)}: respawn failed`, row: { ...r, ...moved, status: 'replaced' } })
      }
    } else if (r.status === 'handing-over' && r.handoverVia === undefined) {
      // It finished before any tool result or message carried the HANDOVER: the message wakes it to write the note.
      await sendHandover($, id, 'ended before seeing it', true)
      return
    } else {
      // It saw the HANDOVER and ended without a note: never handed over again automatically, or a wake would loop.
      await update($, agentsAtom, l => patch(l, id, { status: 'done', noHandover: true, ...DISARMED }))
      await log($, `${label(r)} ended without writing its handover note (none at ${r.notePath}, none it named exists); not handed over again`, 'warn')
    }
  }
  ```
  - `moved` is typed so that `moved.notePath` compiles; for example, give it the type `Partial<AgentRow>`.
- **`respawnFailed`** (R:1002): the patch becomes `{ status: 'respawn-failed', noHandover: true, ...DISARMED }`. Its brief file goes in the run folder: `briefPath = briefPathFor(old.askedNotePath ?? old.notePath)` (R:1006). Its content stays `replacementPrompt(old.brief, old.notePath)`, which names the reported note.
- **`turn.step`** (R:2130): `} else if (r && canHandOver(r) && !r.noHandover) {`. The pane and `/orch handover` keep calling `startHandover` unchanged: a person may still hand such an agent over.

**Failing tests first (RT)**, appended at the end of the file. Shared helpers:
```ts
const ASKED = `${RUN_DIR}/handover/impl-1-agent1-1.md`
const FALLBACK = '/repo/.worktrees/t1/handover-impl-1.md'
/** impl-1 (agent1) past the threshold, its HANDOVER carried by a tool result. */
const pastThreshold = async ($: Engine, w: World) => {
  await running($, w)
  w.tokens.set('agent1', 460_000)
  await step($, 'agent1')
  await tool($, 'agent1')
}
const activity = (w: World) => w.files.get(`${RUN_DIR}/activity.log`) ?? ''
```

`describe('a note at a path the agent reports')`:
1. `a note at a path in the final reply is taken, and the replacement starts from it`:
   - setup: `pastThreshold`; `w.files.set(FALLBACK, '# note')`; ``complete($, 'agent1', `HANDED OVER: note at ${FALLBACK}.`)``; `settle`;
   - `row(w,'agent1')` contains `{ status: 'replaced', notePath: FALLBACK, askedNotePath: ASKED }`;
   - `w.spawns` has length 2, and `w.spawns[1]!.prompt` contains `` `Start from the handover note at ${FALLBACK}` ``;
   - `activity(w)` contains `` `handed over (${FALLBACK}; reported` ``.
   - **Fails today:** a HANDOVER message is sent (F10), and the status is `handing-over`.
2. `the parent is told the reported note`:
   - `family`; agent2 at 460k, `step`, `tool`; write `/wt2/handover.md`; `complete` naming it; `settle`;
   - the message to agent1 contains `note at /wt2/handover.md` and `Replacement id agent3`.
3. `a path named in a SubagentHandback counts, though the final reply names none`:
   - `pastThreshold`; write `FALLBACK`; ``call($, 'agent1', 'SubagentHandback', { message: `P1: handed over, note ${FALLBACK}` })``; `complete($, 'agent1', 'done')`; `settle`;
   - `notePath` is `FALLBACK`.
4. `a path named in a SendMessage counts`: as test 3, with ``call($, 'agent1', 'SendMessage', { to: 'main', message: `note at ${FALLBACK}` })``.
5. `a path named before the HANDOVER is not kept`:
   - `running`; ``call($, 'agent1', 'SendMessage', { to: 'main', message: `see ${FALLBACK}` })`` at 300k;
   - then the threshold, `step`, `tool`, write `FALLBACK`, `complete($,'agent1','x')`;
   - the status is `done` and `w.spawns` has length 1.
6. `a missing, empty or relative path is not taken`, as three cases with the same expectations:
   - named but not written;
   - written as `'  \n'`;
   - written at key `notes/h.md`, with the reply naming `notes/h.md`.
   - Each time the status is `done`, `noHandover` is true, `w.spawns` has length 1, and the activity log has `ended without writing its handover note`.
7. `handover paths are tried first`: `/wt/reports/P1.md` and `/wt/handover.md` are both written and named in that order; `notePath` is `/wt/handover.md`.
8. `the asked path wins when it exists`: `ASKED` and `FALLBACK` are both written, and `FALLBACK` is named; `notePath` is `ASKED` and `askedNotePath` is undefined.
9. `another agent's note is never taken`:
   - `running`; agent1 hands over normally (write `ASKED`, `complete`, `settle`), and agent2 replaces it;
   - `w.tokens.set('agent2', 100_000)`, `step`, then 460k, `step`, `tool`;
   - ``complete($, 'agent2', `continued from ${ASKED}`)``, `settle`;
   - `row(w,'agent2')!.status` is `done`, and `w.spawns` has length 2.
10. `the roster and state record a reported note`: after test 1, `/orch roster` text contains `` `${FALLBACK} (reported)` ``, and `snapshot(w)` agent1 has `askedNotePath: ASKED`.
11. `a failed respawn from a reported note keeps its brief file in the run folder`:
    - `family`, `w.spawnDeny = 'nope'`, agent2 hands over to `/wt2/handover.md` (as test 2);
    - `w.files.get(\`${RUN_DIR}/handover/impl-2-agent2-1.brief.md\`)` contains `/wt2/handover.md`;
    - the notice to agent1 names `/wt2/handover.md` and that brief file.
12. `the HANDOVER and the clause offer the fallback`:
    - `pastThreshold`'s HANDOVER context contains `anywhere you can`;
    - `w.spawns[0]!.prompt` contains `If you cannot write to that path`.

`describe('no HANDOVER after a failed handover')`:
1. `an agent that saw its HANDOVER and ended without a note is done, and not sent it again`:
   - `pastThreshold`; `complete($,'agent1','cannot write')`; `settle`;
   - status `done`, `noHandover` true;
   - `w.sent.filter(m => m.text.includes('HANDOVER'))` is empty.
   - **Fails today** (F10, F11 step 2).
2. `woken past the threshold, it is not handed over again`:
   - after test 1, `step($,'agent1')`: status `running`;
   - `(await tool($,'agent1')).context` has no entry containing `HANDOVER`;
   - `handovers` is 1, and `notePath` is still `ASKED`;
   - `activity(w)` has exactly one `HANDOVER goes with its next tool result`.
   - **Fails today** (F11 steps 4-5).
3. `nor after its HANDOVER came as a message`:
   - `running`; agent1 at 460k; `step` (no `tool`); `complete($,'agent1','stopped')`; `settle` (one HANDOVER message, as RT:428);
   - `complete($,'agent1','still cannot')`: `done`;
   - `step`, `tool`: no HANDOVER, and the HANDOVER message count stays 1.
4. `a respawn-failed agent woken past the threshold is not handed over again`:
   - `family`, `w.spawnDeny='nope'`, agent2 hands over at `ASKED`-style `${RUN_DIR}/handover/impl-2-agent2-1.md`, `settle`;
   - `step($,'agent2')`: `running`;
   - `tool($,'agent2')` has no HANDOVER, and `handovers` is 1.
5. `a person can still hand it over`: after test 2, `$.command.run({ command: 'orch', args: 'handover impl-1' })` text is `HANDOVER sent to impl-1 (agent1).`, and the status is `handing-over`.
6. `an agent marked done by sync that never handed over is still handed over`:
   - `running`; `w.agents = []`; `w.clock.advance(30_000)`: `done`;
   - 460k, `step`: `handing-over`. A regression guard for the revived-agent path.
- The existing RT:428 (`sends HANDOVER to an agent that ended its turn before seeing it…`), RT:3030 and RT:3320 must stay green unchanged. They pin the `handoverVia === undefined` resend and the stalled-to-done path.

**Acceptance:**
- all tests pass; gates green;
- `grep -n "handoverVia !== 'message'" hooks/register.tsx` is empty;
- `grep -n "canHandOver(r) && !r.noHandover" hooks/register.tsx` shows the turn.step line;
- no new `$.state` key.

#### Decisions taken

| question | choice | rejected |
| --- | --- | --- |
| Where the reported path is read | the final reply (`answer`), plus SendMessage/SubagentHandback text captured while `handing-over`/`stalled` (`reportedNotes`) | `report.text` alone (misses a handback after an earlier report, F5); reading the transcript (`$.session.messages`, heavy) |
| Parsing rule | absolute `.md` paths, no spaces (the HANDOVER says so), `handover` in the path first, then order of appearance; leading `//` collapsed; ≤ 10; `.brief.md` and other agents' notes excluded | relative paths (no base to resolve against); preferring the "note at" phrase (one rank is enough); requiring `handover` in the path (the user said accept any) |
| Validation | exists, and its text trimmed is not empty; the asked path keeps today's exists-only check | `fs.stat` size (whitespace-only notes pass) |
| How it is recorded | `notePath` = the note used (replacement, notice and roster follow it, F6-F7), `askedNotePath` = the asked one; roster cell `… (reported)` | a third column (roster tests and readers); overwriting with no trace |
| Brief file of a failed respawn | beside the asked path, in the run folder | beside the reported note (an agent's worktree) |
| Resend after a tool-result HANDOVER | no: only when no HANDOVER reached it (`handoverVia === undefined`), as R:1476's comment says | resending once more (the field loop's first lap) |
| Stopping repeats | `noHandover: true` when the handover fails (done without note) or the respawn fails; checked by the threshold path only | a new status; blocking the pane and `/orch` too (a person may decide) |

---

### Task 3: hand-started replacements are linked by any of the old agent's note paths (register.tsx agent.spawn hook)

**Design.** Import `namesNoteOf`, `awaitsReplacement` from `./core`. In the `agent.spawn` hook, replace the `gap` lookup (R:2052-2060) with:
```ts
// A hand-started replacement for a handover that ended in none (respawn failed, ended without a note, stalled,
// or autoRespawn off) names one of the old agent's notes: link the two. Only the agent that would be told of the
// gap (the old parent's latest) links it: not by name, which the engine may suffix.
const by = e.parentAgentId ?? 'main'
const gap = rows
  .filter(r => r.id !== id && awaitsReplacement(r, cfg.autoRespawn) && namesNoteOf(e.prompt, r) && by === latest(rows, r.parentId ?? 'main'))
  .sort((a, b) => (b.handoverAt ?? 0) - (a.handoverAt ?? 0))[0]
```
The linking body (R:2061-2068) is unchanged: patch old `{ status: 'replaced', replacedBy: id }`, new `{ replaces }`, `adoptChildren`, log `… takes over from its note`, `void stopReplaced($, gap)`. A live (revived) old agent is stopped like any other. Routing after the link needs no change (F14).

**Failing tests first (RT)**, a new `describe('a replacement started by hand is linked')` appended at the end. Helper `doneChild`:
- `family`, then `spawn($, { prompt: 'P3', name: 'kid', parentAgentId: 'agent2' })` and `step($,'agent3')`;
- agent2 at 460k, `step`, `tool`, `complete($,'agent2','cannot write')`, `settle`: agent2 is `done` (Task 2);
- `const NOTE2 = \`${RUN_DIR}/handover/impl-2-agent2-1.md\``.

1. `the parent's spawn naming the asked note links an agent that ended without one`:
   - `spawn($, { prompt: \`P2\n\nStart from the handover note at ${NOTE2}\`, name: 'impl-2-2', parentAgentId: 'agent1' })`;
   - `row(w,'agent2')` contains `{ status: 'replaced', replacedBy: 'agent4' }`;
   - `row(w,'agent4')!.replaces` is `'agent2'`, and `row(w,'agent3')!.parentId` is `'agent4'`;
   - `w.stops` contains `'agent2'`.
   - **Fails today:** status `done` (F13).
2. `a child's SendMessage to the old name then reaches the replacement`:
   - after test 1, `watchSends`-style capture of `to`;
   - `call($,'agent3','SendMessage',{ to: 'impl-2', message: 'R: green' })`;
   - `seen` is `['impl-2-2']`, and `context` contains `impl-2 was replaced by impl-2-2`.
3. `and a child's final answer is forwarded to the replacement`:
   - after test 1, `complete($,'agent3','kid done')`, `complete($, undefined)`, `settle`;
   - one `w.sent` to `agent4` contains `final report of kid`, and none goes to `agent2`.
4. `naming the asked path links a row whose note was reported`:
   - Task 2's test 11 flow (respawn failed; `notePath` `/wt2/handover.md`, `askedNotePath` NOTE2);
   - the parent's spawn whose prompt names only NOTE2 is linked.
5. `naming the agent's note under another run root links it`: in `doneChild`, a prompt with `/elsewhere/handover/impl-2-agent2-1.md` is linked.
6. `with autoRespawn off, the parent's own replacement is linked` (`{ options: { autoRespawn: false } }`):
   - agent2 hands over properly (NOTE2 written): `replaced`, with no `replacedBy`;
   - the parent's spawn naming NOTE2 sets `replacedBy`.
7. `a woken old agent is linked and stopped`: in `doneChild`, `step($,'agent2')` (`running`), then test 1's spawn; it is linked, and `w.stops` contains `'agent2'`.
8. `not linked`, each in `doneChild`:
   - a prompt `P2` naming no note;
   - a prompt naming `/r/handover/impl-2-agent22-1.md`;
   - a spawn by `agent9` naming NOTE2;
   - with autoRespawn on, a `replaced` row with no `replacedBy` (set by editing state as RT:4446-4458 does), whose prompt names its note.
   - Each time, `row(w,'agent2')!.replacedBy` is undefined.
- RT:5126 and RT:5134 (respawn-failed link and its guard), and RT:5415 (manual replacement adopts children and stops the old agent), must stay green unchanged.

**Acceptance:** all tests pass; gates green; `grep -n "r.status === 'respawn-failed' &&" hooks/register.tsx` is empty.

#### Decisions taken

| question | choice | rejected |
| --- | --- | --- |
| Which rows a hand spawn may replace | any subagent asked to hand over (`handovers` ≥ 1) with no `replacedBy`; `replaced` only with autoRespawn off | `respawn-failed` only (today: misses `done`, the field case) |
| What the prompt must name | the note (`notePath`), the asked path (`askedNotePath`), or the mod's pattern `/handover/<slug>-<id>-<n>.md` under any root | the old agent's bare name or id (a brief can mention an agent for many reasons) |
| Who may link | the old agent's parent or its replacement, as today (RT:5126) | anyone, main included |
| Several candidates | the newest `handoverAt` | the first row |
| Routing after the link | unchanged: `redirectTarget`, `forwardTarget`, `adoptChildren`, `latest` (F14) | new routing code |

---

### Task 4: docs (SKILL.md, README.md; content, TDD-exempt)

**SKILL.md**

- §1 step 3 (line 25), append:
  > Every agent writes its handover note there, so the folder must be writable for agents. If the main checkout isn't (another session owns it, or the briefs bar it), set `runRoot` to a writable absolute folder before starting, e.g. `<scratchpad>/orchestrator`. Agents fall back to a path of their own otherwise (see §3), and that works, but it scatters notes.
- §1 step 4 (line 26): add `runRoot` to the settings checked: "… `autoRespawn` and `injectClause` on, and `runRoot` writable for agents (step 3)."
- §2 brief checklist, Standing rules bullet (line 43): add a third paragraph to the quoted rules:
  > If your brief bars the main checkout, the mod's run folder is the exception: `.orchestrator/` there (or the configured `runRoot`) is where handover notes go, and you may write your note there.

  Add one sentence before the quote: "When the brief bars the main checkout, include the exception line; without it an agent can't write its note at the path the mod gives."
- §3 "What the mod does", step 2 (line 64), append:
  > If the agent can't write there, it writes the note anywhere it can (e.g. its worktree) and names the absolute path in its final message (or a SendMessage/SubagentHandback after the HANDOVER). The mod takes the first such path that exists and isn't empty, respawns from it, and marks it `(reported)` in the run roster.
- §3 step 3 (line 65): "Once the agent ends with the note written (or a reported one), …".
- §3 "What the orchestrator must do", first bullet (line 70), after "record the new name and id": add
  > The mod links your spawn as the replacement when its prompt names one of the old agent's note paths: the brief file's text does, and so does a line `Start from the handover note at <path>` with the path the notice gives. An agent that ended without any note is marked `done` and is never handed over again automatically. If its work must go on, spawn a replacement with its original brief plus that start line naming its asked note path (`/orch roster` shows it), so the mod links it and its children's reports reach the new agent.

**README.md**

- Line 11 (step 1), append:
  > If it can't write there (a permission denial, or a brief that bars the folder), the HANDOVER and the clause tell it to write the note anywhere it can and name the absolute path (no spaces) in its final reply.
- Line 12 (step 2), change "When the agent ends with that note written," to:
  > When the agent ends with that note written, or with a note at a path it named (in its final reply, or in a SendMessage or SubagentHandback after the HANDOVER) that exists and isn't empty,

  and add at the end of the step:
  > A note at a reported path is used as is; the roster shows it with `(reported)`, and `state.json` keeps the asked path too. A path with `handover` in it is tried first; relative paths, `.brief.md` files and other agents' notes are never taken.
- Line 17: replace "If the agent ends again without writing its note, it is marked `done` and not respawned." with:
  > An agent that ends before any tool result carried its HANDOVER is sent it once as a message. One that saw it and ends without a note (none at the given path, none it named) is marked `done`, is not respawned, and is never handed over again automatically, even when a message wakes it past the threshold (the pane and `/orch handover` still can). The same goes for a `respawn-failed` agent that is woken.

  In the same paragraph, replace "When the parent spawns an agent whose prompt names that note, the mod links it as the replacement, …" with:
  > When the old agent's parent (or that parent's replacement) spawns an agent whose prompt names one of the old agent's note paths (its note, the path the mod asked for, or any `handover/<name>-<id>-<n>.md` of it), the mod links it as the replacement. That holds whether the old agent is `respawn-failed`, `done` or `stalled` after a handover, woken again, or `replaced` with `autoRespawn` off. The mod moves the old agent's children under the new one, so their reports and messages reach it, and stops the old agent.
- Line 31 (**HANDOVER clause.**), append: "The clause also tells the agent what to do when it can't write at the given path: write the note anywhere it can and give the absolute path in its final message."
- Line 77 (**Records.**):
  - after "`roster.md` (one row per agent: …)", add "; a note the agent wrote elsewhere and reported shows with `(reported)`";
  - before "Set `runRoot` to put run folders elsewhere.", add:
    > If agents can't write to the project (another session owns the main checkout, or their briefs bar it), set `runRoot` to a folder they can write, before the run starts, and have such briefs exempt that folder.
- Line 106 (settings table, `runRoot`):
  > where run folders go (an absolute path); empty means `<project>/.orchestrator`. Set it to a folder agents can write when the main checkout isn't writable for them

**Acceptance:** `claude plugin validate .` passes; no code file touched.

---

### Task 5: version (the orchestrator; content, exempt)

`.claude-plugin/plugin.json` `version` 0.3.17 → **0.3.18**, after Tasks 1-4 are green. It is a patch bump inside this PR, or `/plugin` won't update. It is not assigned to an implementer.

## Existing tests that may need rewriting

None is expected. On a scratch copy with Task 2's `onAgentEnd`/`turn.step`/`respawnFailed` changes, Task 3's link and Task 1's texts, all 689 stayed green. The ones that touch this code, and why they stay:

| test | touches | why it stays green |
| --- | --- | --- |
| CT:221 roster lists every agent | `rosterMarkdown` | asserts `contains('/n.md')`; no `askedNotePath` |
| CT:291-301 handoverMessage | message text | `contains` only; the reply sentences are unchanged |
| RT:385 clause added to a brief | `HANDOVER_CLAUSE` | `contains('HANDOVER')` |
| RT:4950-4990 `isOwnCall` | `HANDOVER_CLAUSE` | uses the imported constant (F3) |
| RT:428, RT:3320, RT:4579 | resend when ended unseen | `handoverVia` is undefined there: no tool call before the end |
| RT:3030 stalled ends without a note | done path | expects `done` and no new send; `noHandover` is extra |
| RT:4441-4475 queued HANDOVER table | `deliverHandover` | unchanged |
| RT:5126, RT:5134, RT:5415 | manual link | guard kept; respawn-failed rows satisfy `awaitsReplacement`; the brief file names `notePath` |

If any of them does fail, it is a defect in the implementation, not a test to rewrite. The one exception is a test that asserts the exact warn text `ended without writing its handover note` as a whole string (none does today): the new text keeps that prefix.

## Out of scope (decided)

- **Telling the parent when an agent ends with no note at all.** Today that is a warn toast only (R:1481), and it stays so. The docs tell the orchestrator how to start a replacement that will be linked (`/orch roster` shows the asked path). A notice like `respawnFailedNotice` for this case would be a follow-up.
- **The main thread's own note** (R:1757) stays under the run folder: main's writes come from the person's session. `runRoot` (Task 4) covers an unwritable root there too.
- **`~` in `runRoot`** is not expanded (R:1939); the docs say "absolute path".

## Manual check (final reviewer)

- **M1**: in a scratch project, set the run folder unwritable for agents: deny `Edit`/`Write` to `.orchestrator/**` in `.claude/settings.local.json`, and set `agentThreshold` low (e.g. 30000). Spawn a named background agent with a long task.
  - At the threshold, its HANDOVER says `anywhere you can`.
  - It writes the note elsewhere and names it.
  - The activity log has `handed over (<path>; reported, … not written)`, and a replacement starts from that path.
  - `/orch roster` shows `<path> (reported)`.
- **M2**: repeat M1 with a brief that tells the agent never to write any note.
  - It ends; the row is `done` with the warn.
  - Messaging it with SendMessage wakes it, and no second HANDOVER follows (activity log, transcript).
  - Spawning a replacement from its parent, with `Start from the handover note at <asked path>`, links it (`takes over from its note`), and a SendMessage to the old name is redirected.
