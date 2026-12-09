# Agent Teams & Swarms

> A **swarm** (or agent team) is a group of agents that share a task list, claim work, and message each other, instead of reporting only to one parent.

With sub-agents, the parent does all the coordinating. In a swarm, the agents coordinate among themselves through shared state.

## Short video

[![Claude Code Agent Teams Explained (Complete Guide) — Mark Kashef (23 min, February 2026)](https://img.youtube.com/vi/1jlKUxqRQAw/0.jpg)](https://youtu.be/1jlKUxqRQAw "Claude Code Agent Teams Explained (Complete Guide) — Mark Kashef")

## Shape of a team

```mermaid
flowchart TD
    L[Lead] -->|creates tasks| T[(Shared task list)]
    A[Teammate A] <-->|claim / complete| T
    B[Teammate B] <-->|claim / complete| T
    C[Teammate C] <-->|claim / complete| T
    A <-->|messages| B
    B <-->|messages| C
    L <-->|messages| A
```

| | Sub-agents | Team / swarm |
|---|---|---|
| Who coordinates | The parent | Shared task list and messages |
| Workers talk to each other | No (report to parent) | Yes |
| Best for | Focused tasks where only the result matters | Work that needs discussion, challenge or parallel ownership |
| Cost | Lower | Higher: each teammate is a full agent |

## Swarms you can use today

| System | What it is |
|---|---|
| **Claude Code agent teams** (experimental) | A lead session plus teammates. Shared task list with dependencies, a mailbox per agent, tmux split panes. Enable with `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. |
| **Gas Town** (Steve Yegge) | Runs 20–30 Claude Code sessions in tmux with named worker roles. State lives in **Beads**, a git-backed issue tracker built for agents. |
| **Parallel worktrees** | Several agents, each in its own `git worktree` and branch, merged through PRs. Simple, and works with any CLI. |
| **Hosted agents** | Codex cloud, Claude Code on the web, Copilot coding agent: many tasks run in parallel in the cloud, each returning a PR. |

## Starting a Claude Code team

```json
// .claude/settings.json
{ "env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1" } }
```

```text
Create an agent team to investigate why checkout latency doubled last week.
Spawn 3 teammates, each testing a different hypothesis:
- db: slow queries (read logs/db/*.log)
- deploy: changes in last week's commits
- infra: CPU, memory, network metrics in metrics/
Teammates must message each other when they find evidence that rules a
hypothesis in or out. Wait for all three, then write a ranked conclusion
with evidence.
```

Teammates load CLAUDE.md, MCP servers and skills, but **not** the lead's chat history, so give them the details in the spawn prompt.

## Patterns

| Pattern | How it works | Good for |
|---|---|---|
| **Task board** | Agents claim tasks from a shared list with dependencies | Building many independent pieces |
| **Competing hypotheses** | Each agent tests one theory and they challenge each other | Debugging, research |
| **Map-reduce** | Many agents process chunks; one merges | Large corpora, bulk review |
| **Debate / vote** | Several agents answer independently, then compare or vote | Judgment calls, reducing single-agent error |
| **Pipeline with owners** | Each agent owns one stage or set of files | Cross-layer changes (API, UI, tests) |

## Coordination rules that prevent chaos

- **One owner per file or task.** Two agents editing one file leads to overwrites.
- **Claims expire.** A claimed task that isn't finished in N minutes goes back on the board (a lease).
- **Tasks are small and self-contained.** About 5–6 tasks per teammate lets the lead rebalance work.
- **Start with 3–5 agents.** Token cost grows with each agent; returns shrink.
- **Results are checkable.** Each task has a done condition the lead or a test can verify.
- **Humans watch early runs.** Unattended teams waste effort.

## Why swarms fail

The MAST study (UC Berkeley, NeurIPS 2025) labelled 1,600+ multi-agent traces and found 14 failure modes in three groups:

| Group | Examples |
|---|---|
| **System design** | Unclear roles, ignoring the task spec, step repetition, no stop condition |
| **Inter-agent misalignment** | Withholding information, ignoring other agents, going off task, reasoning that doesn't match actions |
| **Task verification** | Stopping too early, no verification, wrong verification |

Most failures came from **design**, not the model. Fixes are structural: clear roles, shared state, explicit checks.

### Try this: three ways to build one feature

Build a small app (for example, a CSV upload page with charts) three times:

1. One agent.
2. One agent with three sub-agents (API, UI, tests).
3. An agent team of three with a shared task list.

Record wall-clock time, tokens or cost, merge conflicts, and the number of bugs found by the same test suite.

## Checklist

- Are the tasks truly independent, with one owner each?
- Is there a shared task list with dependencies?
- Can claimed tasks be released if an agent stalls?
- Is there a final verification step owned by one agent or a human?
- Did you compare with sub-agents or a single agent?

## References

- [Claude Code: orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams)
- [Claude Code: git worktrees](https://code.claude.com/docs/en/worktrees)
- [Gas Town — Steve Yegge](https://github.com/steveyegge/gastown)
- [Beads: a memory and issue tracker for coding agents](https://github.com/steveyegge/beads)
- [Why Do Multi-Agent LLM Systems Fail? (MAST)](https://arxiv.org/abs/2503.13657)
- [Don't Build Multi-Agents — Cognition](https://cognition.ai/blog/dont-build-multi-agents)
