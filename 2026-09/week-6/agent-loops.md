# Agent Loops (Ralph)

> An **agent loop** restarts the same agent, with a fresh context, again and again. Progress lives in files, not in the chat.

Long sessions degrade as the context fills up ("context rot"). A loop avoids this: each run reads the plan from disk, does **one** task, saves progress and exits. The next run starts clean.

## Short video

[![Ship working code while you sleep with the Ralph Wiggum technique — Matt Pocock (16 min, January 2026)](https://img.youtube.com/vi/_IK18goX4X8/0.jpg)](https://youtu.be/_IK18goX4X8 "Ship working code while you sleep with the Ralph Wiggum technique — Matt Pocock")

## The Ralph loop

Geoffrey Huntley's original version is one line:

```bash
while :; do cat PROMPT.md | claude ; done
```

```mermaid
flowchart LR
    P[PROMPT.md + AGENTS.md] --> A[Fresh agent]
    A --> R[Read IMPLEMENTATION_PLAN.md]
    R --> T[Pick the most important task]
    T --> W[Do it]
    W --> C{Tests pass?}
    C -->|No| W
    C -->|Yes| S[Commit + update plan]
    S --> X[Exit]
    X --> P
```

The loop itself is dumb. The intelligence is in the **files** it reads and the **checks** that reject bad work.

## The files

| File | Purpose | Who edits it |
|---|---|---|
| `PROMPT.md` | Same instructions every run: "pick one task, do it, test, commit, update the plan" | You |
| `AGENTS.md` | How to build, test and run this project; lessons learned | You and the agent |
| `specs/*.md` | What to build (requirements) | You, with an LLM |
| `IMPLEMENTATION_PLAN.md` | Prioritized task list, the shared state between runs | The agent |
| Tests, lints, type checks | **Backpressure**: reject invalid work | You, then the agent |

## A minimal `PROMPT.md`

```markdown
1. Study specs/* and IMPLEMENTATION_PLAN.md.
2. Choose the single most important unfinished task.
3. Before changing code, search the codebase. Don't assume it isn't implemented.
4. Implement it. Run the tests in AGENTS.md.
5. If tests pass: mark the task done in IMPLEMENTATION_PLAN.md, note anything
   you learned in AGENTS.md, commit, and exit.
6. If you are blocked, write the blocker in IMPLEMENTATION_PLAN.md and exit.
```

## A safer loop script

```bash
#!/usr/bin/env bash
# Usage: ./loop.sh [max_iterations]
max=${1:-20}
for i in $(seq 1 "$max"); do
  echo "=== iteration $i ==="
  claude -p "$(cat PROMPT.md)" --max-turns 50 \
    --allowedTools "Read,Edit,Write,Bash(npm test),Bash(git *)" \
    >> loop.log 2>&1
  grep -q "ALL TASKS DONE" IMPLEMENTATION_PLAN.md && break
done
```

The same works with `codex exec`, `opencode` or other CLIs.

## Principles

- **One task per run.** This keeps each context small and focused.
- **Backpressure beats instructions.** A failing test steers better than a paragraph of rules.
- **Sit on the loop, not in it.** Watch early runs. When it fails a certain way, add a "sign": a line in `AGENTS.md`, a test or a helper function.
- **The plan is disposable.** If the plan goes wrong, delete it and run a planning pass again.
- **Use subagents as extra memory.** The main run schedules; subagents search and read so the main context stays small.

## Safety

Loops run without approval prompts, so the **sandbox is your only security boundary**.

| Risk | Guard |
|---|---|
| Deletes or leaks files | Run in a container or VM with only the repo mounted |
| Uses your credentials | Give it only the keys the task needs |
| Runs forever | Max iterations, `--max-turns`, a token or dollar budget |
| Goes off track | Commit each step; `git reset --hard` to undo; regenerate the plan |
| Pushes bad code | No push rights, or push to a branch that needs review |

## When loops fit

| Good fit | Poor fit |
|---|---|
| Many small tasks with tests (migrations, ports, adding test coverage) | Tasks without an objective check |
| Greenfield code from clear specs | Work that needs human judgment at each step |
| Overnight batch work | Anything touching production or money |

## Checklist

- Is there a plan file the agent updates every run?
- Do tests or checks reject bad work automatically?
- Is it sandboxed, with a maximum number of iterations?
- Does every iteration commit, so you can undo?
- Are you reading the log and adding signs?

## References

- [Ralph Wiggum as a "software engineer" — Geoffrey Huntley](https://ghuntley.com/ralph/)
- [The Ralph Playbook — Clayton Farr](https://github.com/ClaytonFarr/ralph-playbook)
- [Effective harnesses for long-running agents — Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Context rot — Chroma research](https://research.trychroma.com/context-rot)
- [Loop Engineering (Week 5)](../week-5/loop-engineering.md)
