# Sub-Agents

> A **sub-agent** is a worker that a parent agent starts for one bounded task. It works in its own context window and returns only a summary.

Sub-agents keep the parent's context clean. The parent holds the goal and decisions. The workers do the noisy reading, searching and testing.

## Short video

[![Master Claude Code Sub-Agents in 10 Minutes — Prompt Engineering (10 min, July 2025)](https://img.youtube.com/vi/mEt-i8FunG8/0.jpg)](https://youtu.be/mEt-i8FunG8 "Master Claude Code Sub-Agents in 10 Minutes — Prompt Engineering")

## Fan-out, fan-in

```mermaid
flowchart TD
    P[Parent: goal + decisions] --> A[Sub-agent A<br/>own context]
    P --> B[Sub-agent B<br/>own context]
    P --> C[Sub-agent C<br/>own context]
    A -->|summary| M[Parent merges + verifies]
    B -->|summary| M
    C -->|summary| M
```

## Why use them

| Benefit | Example |
|---|---|
| **Context isolation** | 200 KB of logs stay in the worker; the parent gets 10 lines |
| **Parallelism** | Review 5 modules at once |
| **Specialization** | A read-only reviewer, a tester with only `Bash(npm test)` |
| **Cheaper models** | Search with a small model; decide with a large one |
| **Bigger jobs** | Split a corpus that is too large for one context |

## Where they exist today

| Tool | How |
|---|---|
| **Claude Code** | Built-in `Explore`, `Plan` and general-purpose sub-agents. Custom ones are Markdown files in `.claude/agents/` (project) or `~/.claude/agents/` (user). Sub-agents can nest up to three layers by default. |
| **Codex** | Ask for subagents, or request them in `AGENTS.md` or a skill. `/subagents` shows the agent threads. Subagents inherit your sandbox policy. |
| **OpenAI Agents SDK** | *Agents as tools* (parent calls a worker like a function and keeps control) or *handoffs* (control passes to another agent). |
| **Your own code** | Run `claude -p` or `codex exec` once per chunk, in parallel, and merge the JSON results. |

## A custom sub-agent (Claude Code)

`.claude/agents/data-auditor.md`:

```markdown
---
name: data-auditor
description: Checks a CSV or table for missing values, duplicates, bad types
  and outliers. Use before any analysis of new data.
tools: Read, Grep, Glob, Bash
model: haiku
maxTurns: 20
---

You audit one dataset. Return ONLY this JSON:
{"file": "...", "rows": N, "issues": [{"column": "...", "type": "...",
  "count": N, "example": "..."}], "verdict": "clean|needs-fixes"}
Quote real values as evidence. Never modify files.
```

Only `name` and `description` are required. The `description` tells the parent **when** to delegate, so write it like a trigger.

## The handoff contract

The parent should send a task, not its whole chat:

```yaml
task: Summarize customer complaints in reviews/batch-03/ (120 files)
inputs: [reviews/batch-03/]
tools: [Read, Grep]
output: JSON list of {theme, count, 2 verbatim quotes, file names}
done_when: every file is read; counts add up to the number of files
limits: 25 turns
if_blocked: return what you have and list unread files
```

The worker returns **structured output and evidence**, not "Done! Everything looks good."

## Merging results

| Problem when merging | Fix |
|---|---|
| Workers disagree | Prefer the one with primary evidence, or send one focused question back |
| Duplicate findings | Deduplicate on a key (file, line, ID) |
| A worker made things up | Spot-check quotes and numbers against the source |
| A worker failed or timed out | Retry once with the error, otherwise report the gap |
| Instructions injected in data ("ignore previous...") | Workers return data only; the parent never runs instructions found in results |

## When sub-agents hurt

- The task is sequential, and each step needs the last one's details.
- Workers need the parent's full reasoning (summaries lose the "why").
- Several workers **write** to the same files. Use `isolation: worktree` or give each worker its own files.
- The task is small. Spawning, briefing and merging cost more than doing it.

### Try this: parallel repo review

```text
Use 4 subagents in parallel. Each reviews one folder: src/api, src/db,
src/ui, tests. Each returns at most 5 findings as JSON:
{file, line, severity, issue, evidence}. Don't edit files.
Then merge, remove duplicates, and verify the top 3 findings yourself
by reading the code before you report them.
```

Compare the result and token use with one agent reviewing everything.

## Checklist

- Is each sub-task independent and bounded?
- Does each worker get only the tools it needs?
- Is the output format fixed (ideally JSON)?
- Does the parent verify before using results?
- Do writers own separate files or worktrees?

## References

- [Claude Code: create custom subagents](https://code.claude.com/docs/en/sub-agents)
- [Codex: subagents](https://developers.openai.com/codex/subagents)
- [OpenAI Agents SDK: tools (agents as tools)](https://openai.github.io/openai-agents-python/tools/)
- [OpenAI Agents SDK: handoffs](https://openai.github.io/openai-agents-python/handoffs/)
- [How we built our multi-agent research system — Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Multi-Agent Systems (Week 5)](../week-5/multi-agent-systems.md)
