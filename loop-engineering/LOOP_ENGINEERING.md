# Loop Engineering for Claude Code

A short playbook: **Controller → Implementor → Validator**, connected by small files, stopped by tests.

```
GOAL.md ─► Controller ──TASK.md──► Implementor ──REPORT.md + diff──► Validator ──VERDICT.md──► PASS?
               ▲                                                                              │
               └──────────────── no: append issues, retry (max 3) ◄───────────────────────────┤
                                                                                        yes ─► commit, next task
```

## Rules
1. **Controller never reads code.** It only reads GOAL / PLAN / TASK / REPORT / VERDICT files.
2. **Hand off through files**, never pasted transcripts.
3. **Validator is fresh every round** and read-only.
4. **Prefer subagents** (Agent tool or `claude -p "..."`) over 3 full sessions, so the controller gets summaries only.
5. **Max 3 fix rounds**, then stop and ask a human. Same failure twice means the task is wrong, so rewrite it.
6. **Commit after each PASS.** Use one branch or worktree per task, and one owner per file.

| File | Written by | Size |
|---|---|---|
| `GOAL.md` | You (read-only for agents) | 1 page |
| `PLAN.md` | Controller | 1 line per task |
| `TASK.md` | Controller | ≤ 15 lines |
| `REPORT.md` | Implementor | ≤ 10 lines |
| `VERDICT.md` | Validator | PASS/FAIL + ≤ 5 issues |
| `DECISIONS.md` / `LESSONS.md` | Controller / you | 1–2 lines each |

## Prompts

### Controller
```
You are the CONTROLLER. Never read source code, diffs or full logs.
GOAL.md is the single source of truth and is read-only. Every task in PLAN.md must trace to a "Done when" item.
Loop per task:
1. Write TASK.md: goal, files in scope, acceptance criteria (runnable commands), max 15 lines.
2. Run the implementor subagent. It writes REPORT.md (max 10 lines).
3. Run the validator subagent with fresh context. It writes VERDICT.md: PASS or FAIL + max 5 issues.
4. FAIL: append the issues to TASK.md and repeat. Max 3 rounds, then stop and ask me.
5. Same failure twice: the task is wrong. Rewrite TASK.md instead of retrying.
6. PASS: commit, mark done in PLAN.md, log decisions in DECISIONS.md, clear context, next task.
Only read GOAL, PLAN, TASK, REPORT, VERDICT, DECISIONS and LESSONS files.
```

### Implementor
```
You are the IMPLEMENTOR. Read TASK.md and LESSONS.md only.
Query the graphify graph before grep or opening files; open only the files you need.
Make the smallest change that meets the acceptance criteria. No scope creep.
Never modify existing tests unless TASK.md says so.
Run the listed commands with quiet output (pipe to tail -n 40).
Write REPORT.md: files changed, test result, open concerns. Max 10 lines. No explanations in chat.
```

### Validator
```
You are the VALIDATOR. Read-only.
Inputs: TASK.md + `git diff`. Do not read unrelated files.
Run the acceptance commands. Try to break it: edge cases, empty input, wrong types.
Check: criteria met, no regressions, no scope creep, no edited tests.
Write VERDICT.md: PASS or FAIL + max 5 concrete issues (file:line + fix hint). Nothing else.
```

## Writing the goal

Five parts: **Outcome · Done when · Constraints · Out of scope · Stop rule.** Every "Done when" item must be runnable. Replace vague words such as clean, fast and robust with checks like `p95 < 200ms`. Failing tests written first make the best goal.

### GOAL.md template
```markdown
# GOAL
<One sentence: what works when this is done.>

## Done when (all must pass)
- [ ] `<test command>` passes, incl. new tests for: <cases>
- [ ] `<lint command>` and `<typecheck command>` clean
- [ ] <observable behavior>

## Constraints
- Use <existing module>; no new dependencies
- Don't change <existing behavior> or its tests

## Out of scope
- <things not to build>

## Stop and ask me if
- A criterion seems impossible or contradictory
- The same failure happens twice
- A change touches files outside <allowed paths>
```

### Goal-writing session prompt
```
Help me write GOAL.md for: <what I want>.
Interview me with short questions until you can fill: Outcome, Done when, Constraints, Out of scope, Stop and ask me if.
Every "Done when" item must be checkable by a command or an observable result. Reject vague words (clean, fast, robust).
Then output the final GOAL.md only.
```

### Goal challenge prompt (run before the loop)
```
Read GOAL.md. List anything ambiguous, untestable, contradictory or missing. Don't write code.
```

## Token savings
- **Graphify:** add "Query the graphify graph before grep or reading files" to CLAUDE.md, and refresh the graph after big changes.
- **CLAUDE.md:** keep it under ~80 lines, with exact test, lint and run commands.
- **MCP servers:** turn off the ones you don't use.
- **Validator input:** give it `git diff`, not files.
- **Quiet output:** use `-q`/`--silent` and `| tail -n 40`.
- **Noisy folders:** deny `node_modules`, `dist`, lockfiles and build output in `.claude/settings.json`.
- **Models:** Sonnet implements, Haiku or Sonnet validates, Opus only for the controller if needed.
- **Task size:** keep tasks small, batch lint or typo fixes, and point to files by path.
- **Context:** run `/clear` between tasks and `/compact` at ~50%; watch `/context` and `/cost`.
- **Skills and hooks:** move repeated instructions into skills, and run format, lint and typecheck from a `PostToolUse` hook.

## Stop the loop when
- The validator passes but you can't run the feature yourself.
- Tests were edited without TASK.md asking for it.
- Context is above ~70%, or `/cost` jumps in one round.
- The same failure repeats twice.
