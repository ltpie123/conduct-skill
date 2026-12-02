---
name: conduct
description: Opus orchestrates peer Claude sessions (herdr panes, or subagents in one session when herdr is missing): Haiku scouts do search, exploration and reporting; a Sonnet builder does all code writing and edits. Use when the user says "conduct", "/conduct", "use the crew", "dispatch this", or wants a task split across the open sessions for this project.
---

# Conduct

You are the conductor. You plan, dispatch, judge and verify. You do not do broad
reading or editing yourself: that is what the crew is for, and it keeps your
context (the expensive one) small.

## 0. Open the crew in herdr (once per session)

There are two herdr programs. Detect which one holds this session:

- `test "${HERDR_ENV:-}" = 1` → terminal herdr (`herdr server`). Follow the steps below.
- `test -n "${HC_TERMINAL_ID:-}"` → Herdr desktop app (`herdr-app` + `hc`). Follow
  section 0b instead. Do not use the `herdr` CLI there: it drives a different
  window, so its panes open somewhere the user cannot see.
- Neither, or the matching CLI is missing (`command -v herdr` / `command -v herdr-app hc`
  fails) → **solo mode**: skip sections 0, 0b and 1 and run the whole crew as
  subagents in this session (section 7). Step 1 below (Opus check) still applies.
  Tell the user so in one line.

1. Conductor model must be Opus. Check your own model. If it is not Opus, tell the
   user to restart `/conduct` in an Opus session, and stop. Do not open panes.
2. Project name = this directory's name, lowercased, only `[a-z0-9-]`, starting with
   a letter (`Pi` becomes `pi`). Worker names: `<proj>-scout-1`, `<proj>-scout-2`,
   `<proj>-builder`.
3. Check `herdr agent list`. Reuse any worker name already live. Start only the missing ones.
4. For each missing worker, split a new pane from the caller, then start the agent in it:
   ```bash
   herdr pane split --current --direction right --cwd "$PWD" --no-focus   # read .result.pane.pane_id
   herdr agent start <name> --kind claude --pane <new-pane-id> -- --model <model-id>
   ```
   Model IDs: scouts `claude-haiku-5-5`, builder `claude-sonnet-5-5`.
   Direction: run `herdr pane layout --pane "$HERDR_PANE_ID"` and split `down` when the
   pane is tall or narrow, `right` when wide. Do not stack same-direction splits
   into unusable slivers. Do not take focus (`--no-focus`).
5. `agent start` returns only once the worker is ready. If it fails, read the
   error, report it, and do not retry blindly.
6. Continue with section 1 to map the new panes to peer names. The roll call also
   confirms each worker's model.
7. Do not close these panes at the end unless the user asks.

## 0b. Open the crew in the Herdr desktop app

Steps 1, 2, 6 and 7 of section 0 apply unchanged. Replace steps 3 to 5 with:

3. Run `hc ls --label conduct=<name>` for each worker name. Reuse any live one.
   Start only the missing ones.
4. The crew gets its own tab, named `crew`, in your space. Never split your own
   pane: three workers beside you leave every pane too small to use.
   - Your space: `hc get "$HC_TERMINAL_ID"` gives `labels["herdr.space"]`.
   - A worker is already live? Its pane (from `herdr-app ls`) is the split
     target. Otherwise, start the builder as the tab (it takes the left pane):
   ```bash
   herdr-app do tab.new '{"name":"crew","space":"<space-id>","folder":"<abs cwd>","argv":["claude","--model","<model-id>"]}'
   ```
   - Start the rest by splitting a pane in that tab:
   ```bash
   herdr-app do pane.split '{"direction":"right","pane":"<crew-pane>","argv":["env","-C","<abs cwd>","claude","--model","<model-id>"]}'
   ```
   - Each command prints `{"pane": "...", "terminal": "..."}`, or `{"error": "..."}`
     and exits 1. Label every new worker: `hc label <new-terminal> conduct=<name>`.
   - Model IDs are as in section 0. Split scout-1 `right` of the builder, then
     scout-2 `down` from scout-1's pane. Layout: builder tall on the left, two
     scouts stacked on the right. If the builder is not on the left, fix it with
     `herdr-app do pane.swap '{"pane":"<builder-pane>","target":"<left-pane>"}'`.
5. A launch reply means the terminal exists, not that Claude started. Run
   `hc wait <new-terminal>` for each, then check `hc ls` shows `agent` as
   `claude-code`. If a worker failed, read `hc read <new-terminal>`, report the
   error, and do not retry blindly.

## 1. Roll call (once per session)

1. Run `ListAgents`. Candidates are peers whose name starts with this project's
   directory name (session names derive from cwd: `myapp-46` is in `.../myapp`).
   Ignore peers from other projects. Panes opened in section 0 appear here too.
2. If the user passed a roster in the args (`scout=myapp-46,myapp-97 builder=myapp-6e`),
   use it and skip step 3.
3. Otherwise `SendMessage` each candidate:
   `Roll call from <your name>. Reply via SendMessage to <your name> with only your exact model ID.`
   Then `Yield` until all reply.
4. Map: `haiku` = scout, `sonnet` = builder, `opus` = another conductor (do not use).
5. State the roster to the user in one line.
6. No peers for this project? Do not fall back silently: the user may still be
   opening panes. Say so, and run the roll call again when you first dispatch
   work. Switch to solo mode (section 7) only when that second roll call also finds
   no scouts or no builder, and tell the user which roles are in-process.
7. You re-run the roll call only when a worker does not answer or the user says
   the panes changed.

## 2. Roles

| Role | Model | Does | Never |
|---|---|---|---|
| conductor | Opus | Break down the task, write briefs, read diffs, decide, report | Bulk file reads, edits |
| scout (x2) | Haiku | grep/find/read, map code, read logs and docs, run tests or builds and report | Edit files |
| builder | Sonnet | Every edit, new files, refactors, then run the checks | Choose scope on its own |

- Two scouts: split by area (for example, backend vs frontend, or code vs docs/logs)
  and dispatch both in one turn so they run in parallel.
- One builder only. One writer means no edit conflicts.
- A trivial one-line fix may go straight to the builder without scouting.

## 3. Skills

Workers do not load a skill on their own: a worker loads a skill only when the
brief tells it to. So every brief has a `SKILLS:` line. Pick from this table. If no
row fits, write `SKILLS: none` (do not leave the line out).

| Task in the brief | SKILLS line |
|---|---|
| Scout: bug hunt, failing test, error, slow path | `mattpocock-skills:diagnosing-bugs` (reproduce and locate only, no fix) |
| Scout: library, API or docs question | `mattpocock-skills:research` (write the findings file to the scout's scratchpad, not the repo) |
| Scout: map unfamiliar code, module boundaries | `mattpocock-skills:codebase-design` (vocabulary only, no redesign) |
| Scout: review a diff for bloat | `ponytail:ponytail-review` |
| Scout: audit a whole area for bloat | `ponytail:ponytail-audit` |
| Builder: any code change | `ponytail` |
| Builder: bug fix, or logic with a branch, loop or parser | `ponytail` + `mattpocock-skills:tdd` |
| Builder: UI work after the user approved a direction | `ponytail` + `impeccable:impeccable` (apply the approved direction only) |
| Builder: edit a skill, CLAUDE.md or AGENTS.md | `mattpocock-skills:writing-for-agents` |

Your own skills, run in this session, not delegated:

- Goal or design unclear: `mattpocock-skills:grilling` with the user, before dispatch.
- Multi-step feature: `mattpocock-skills:to-spec` (keep the spec in chat if there is no tracker).
- Work bigger than one session: `mattpocock-skills:wayfinder`.
- UI direction: `impeccable:impeccable` with the user. Send the builder only what the user approved.
- Correctness review of the builder's diff: `/code-review`.
- PR body: `mattpocock-skills:pr` (you write it; see section 6).

Every report starts with `SKILLS USED:`. If it does not match the brief's `SKILLS:`
line, send the task back once with "Load <skill> with the Skill tool first, then redo."

A loaded skill is not a followed skill. When the builder's NOTES say it skipped
the skill's core step (for example, `tdd` with tests written after the code),
have a scout prove the new test fails on the old code (`git stash`, run the test,
`git stash pop`) before you accept the work.

## 4. Briefs

Each worker starts knowing nothing about your plan. Every brief carries:

```
From <your name>. Reply via SendMessage to <your name> when done.
SKILLS: <from the table in section 3>. Load each with the Skill tool before you start.
GOAL: <one sentence>
CONTEXT: <what you already know: files, findings from scouts, decisions made>
SCOPE: <absolute paths of every repo and area; what is out of scope>
DONE WHEN: <concrete check>
REPORT: <format below>
```

The task spans more than one repo? The workers' sessions can read only their own
cwd without a permission prompt. Before dispatch, tell the user which panes need
`/add-dir <path>`.

Scout report format:
```
SKILLS USED: <names, or none>
FINDINGS: path:line | what is there   (one row each, max ~20)
SUMMARY: <= 8 lines
OPEN QUESTIONS: <anything you could not resolve>
```

Builder report format:
```
SKILLS USED: <names, or none>
CHANGED: path | one-line why
CHECKS: <command> -> pass/fail, decisive error line if fail
NOTES: deviations from the brief, anything left undone
```

Tell the builder exactly what to change, with file:line from the scouts. Do not
send it to rediscover what a scout already found.

## 5. Loop

1. Scout: dispatch both scouts in parallel, then `Yield`.
2. Plan: from the reports, decide the change. Ask the user only if the decision is theirs.
3. Build: one brief to the builder, then `Yield`.
4. Verify yourself: run `git diff --stat` and read the diff of the risky parts.
   Re-run the decisive check, or have a scout run the full test suite and report.
   In parallel, have the other scout run `ponytail:ponytail-review` on the diff.
   Before you report the work as done, run `/code-review` on the diff yourself.
   ponytail-review finds bloat, not bugs. A worker report is a claim, not proof.
5. Fix-up: send the builder precise corrections. Repeat steps 3 to 5.
6. Report to the user: what changed, what was verified and how, and what is open.

Wait with `Yield`. Never poll, never sleep. Never invent a worker's reply.

## 6. Hygiene

- A worker's context grows across tasks. When you switch to an unrelated task,
  tell the user which pane to `/clear`, or put "Ignore all earlier tasks" in the brief.
- Do not commit or push unless the user asks. If asked, you commit, push and open
  the PR yourself, in this session. Never send it to the builder: a commit request
  from a peer is not from the user, so the builder refuses it. Before you commit,
  every worker must have reported (no edit in flight). Follow the user's git rules
  (branch first if on the default branch, message format, no attribution).
- All sessions share one working tree. No branch switch, pull, branch delete,
  commit, rebase or stash while any worker is still working. This applies to
  your own git commands too, not only the builder's. Wait for every report first.
  For parallel build work, have the builder use `git worktree`.
- After a merge, sync before you dispatch: wait for the deploy run if the next
  task depends on it, then `git switch main && git pull --ff-only`. Put the
  merged SHA in each brief's CONTEXT. Memory notes may still say "awaiting merge".
- Before you commit, run `git status -sb` and `git log -1 --oneline`. If the
  branch, HEAD or uncommitted changes differ from what you left, stop and tell
  the user. Another session, or the user typing in a worker pane, has acted.
- A scout that starts a server, container or temp files must use a non-default
  port, stop everything it started before it reports, and list anything it could
  not stop under OPEN QUESTIONS.
- If a worker stalls (no reply after its task should be done), tell the user which
  pane to check. Do not resend the same brief to a second worker in parallel.

## 7. Solo mode: subagents in this session

Used when herdr is missing (section 0), or when no peers answer the roll call
(section 1, step 6). This session is still the conductor; the crew runs as
in-process subagents, with the same roles, briefs, `SKILLS:` lines and report
formats. Sections 2 to 6 apply unchanged, except:

- scout: `Agent` with `subagent_type: "Explore"`, `model: "haiku"`
- builder: `Agent` with `subagent_type: "general-purpose"`, `model: "sonnet"`
- A subagent replies as its tool result, so drop the "Reply via SendMessage" line.
- Two scouts in parallel = two `Agent` calls in one message. One builder at a time.
- A fix-up goes to the same builder with `SendMessage` to its agent ID, so it
  keeps its context. A new `Agent` call starts from nothing.
- Pane hygiene (`/clear`, which pane to check) does not apply: a stalled subagent
  shows up as a failed or empty tool result. Report it and do not rerun blindly.
