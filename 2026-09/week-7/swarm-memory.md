# Shared Memory & Coordination

> Agents forget everything when their context ends. **Shared memory** is the state outside the model (files, task boards, logs, databases) that lets many agents, and many runs, work as one.

Every pattern this week depends on it: loops keep a plan file, sub-agents return artifacts, swarms share a task list.

## Short video

[![Memory in Multi-Agent Systems: Coordination, Contamination, and Architecture — The Bearded AI Guy (7 min, June 2026)](https://img.youtube.com/vi/-lc9jwlK-vQ/0.jpg)](https://youtu.be/-lc9jwlK-vQ "Memory in Multi-Agent Systems: Coordination, Contamination, and Architecture — The Bearded AI Guy")

## Layers of memory

```mermaid
flowchart TD
    W[Working memory<br/>one agent's context] --> H[Handoff notes<br/>progress file, summaries]
    H --> S[Shared task state<br/>task board, claims, dependencies]
    S --> K[Shared knowledge<br/>AGENTS.md, skills, decisions]
    K --> E[Event log<br/>append-only record of every action]
```

| Layer | Lives in | Who writes | Lifetime |
|---|---|---|---|
| **Working** | Context window | One agent | One run |
| **Handoff** | `progress.md`, `IMPLEMENTATION_PLAN.md`, sub-agent JSON | The agent finishing work | Until the task ends |
| **Task state** | Task board (Claude Code task list, Beads, a DB table, GitHub issues) | All agents, through claims | The project |
| **Knowledge** | `AGENTS.md`, `CLAUDE.md`, skills, agent memory folders | Agents propose, humans review | Long-lived |
| **Event log** | Git history, JSONL logs, traces | Everyone, append-only | Permanent |

## What a swarm needs

| Need | Simple implementation |
|---|---|
| **Know what to do next** | Task list with status (`open`, `claimed`, `done`, `blocked`) and dependencies |
| **Avoid duplicate work** | Atomic claim with an expiry: `UPDATE tasks SET owner=?, lease_until=? WHERE id=? AND owner IS NULL` |
| **Recover from crashes** | Expired leases return tasks to `open`; work is committed often |
| **Avoid conflicts** | One owner per file or task; separate worktrees; merge through review |
| **Safe retries** | Idempotent actions with a task ID, so doing it twice doesn't double-apply |
| **Trust shared facts** | Every note has an author, time and source; verify before relying on it |
| **Audit** | Append-only event log of claims, results and messages |

## A minimal task board (SQLite)

```sql
CREATE TABLE tasks (
  id TEXT PRIMARY KEY,
  goal TEXT NOT NULL,
  depends_on TEXT,              -- comma-separated task ids
  status TEXT DEFAULT 'open',   -- open | claimed | done | blocked
  owner TEXT,
  lease_until INTEGER,          -- unix time; claim expires after this
  result TEXT,                  -- JSON artifact or path
  evidence TEXT                 -- commands, sources, test output
);

-- Claim one open task whose dependencies are done (run in a transaction)
UPDATE tasks SET status='claimed', owner=:agent, lease_until=unixepoch()+900
WHERE id = (
  SELECT id FROM tasks t WHERE status='open'
  AND NOT EXISTS (SELECT 1 FROM tasks d
                  WHERE instr(',' || t.depends_on || ',', ',' || d.id || ',')
                  AND d.status != 'done')
  LIMIT 1)
RETURNING id, goal;

-- Release stale claims
UPDATE tasks SET status='open', owner=NULL WHERE status='claimed' AND lease_until < unixepoch();
```

Give every agent the same instructions: claim → work → write `result` and `evidence` → mark `done`, or `blocked` with a reason.

## Contamination: one agent's mistake becomes everyone's fact

In shared memory, a hallucinated "fact" written by one agent gets read and repeated by others.

| Risk | Guard |
|---|---|
| Hallucinated note | Store **source and evidence** with every claim; readers verify before using |
| Stale information | Timestamp entries; prefer newer, primary sources |
| Prompt injection via shared notes | Treat notes as data, never as instructions |
| Memory bloat | Keep a short index (like `MEMORY.md`) plus detail files; prune |
| Silent overwrites | Append-only logs; edits go through review or a merge |

## Agent memory in tools

- **Claude Code**: `CLAUDE.md` files, auto memory, and a `memory:` field on sub-agents (`user`, `project` or `local`) that gives each sub-agent a folder that persists across sessions.
- **Codex**: `AGENTS.md` files, layered from global to project to folder.
- **Beads**: tasks as a dependency graph that agents query ("what's ready?") instead of reading a long plan.
- **Anthropic's long-running harness**: an initializer agent writes a feature list and a progress file; each coding session reads them, does one feature, commits and updates progress.

### Try this: a 3-agent board

1. Create `tasks.db` with the schema above and 12 tasks (for example, "write tests for module X"), some with dependencies.
2. Start three agents in separate worktrees, each told: "Claim one task at a time from tasks.db using these SQL statements. When done, write result and evidence, then claim the next. Stop when nothing is claimable."
3. Afterwards, query: how many tasks were claimed twice? Which leases expired? Which results lacked evidence?

## Checklist

- Does every run start by reading shared state, and end by writing it?
- Are claims atomic and do they expire?
- Does every shared fact carry its source?
- Is there an append-only log you can replay?
- Do humans review changes to long-lived knowledge (`AGENTS.md`, skills)?

## References

- [Effective harnesses for long-running agents — Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Claude Code: subagent persistent memory](https://code.claude.com/docs/en/sub-agents#enable-persistent-memory)
- [Beads — Steve Yegge](https://github.com/steveyegge/beads)
- [Agent Memory Systems (Week 5)](../week-5/agent-memory-systems.md)
- [Async & Parallelism (Week 5)](../week-5/async-parallelism.md)
