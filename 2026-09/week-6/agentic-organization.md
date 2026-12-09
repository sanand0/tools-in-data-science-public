# Agentic Organization

> **Agentic organization** is how you split work between you, one agent, agent loops, sub-agents and swarms, and how you check what comes back.

Week 5 covered how one agent works. This week covers how to run many of them. Your job moves from doing the work to **specifying, delegating, coordinating and verifying** it.

## Short video

[![Claude Subagents vs Agent Teams: What's the difference? — Shaw Talebi (25 min, March 2026)](https://img.youtube.com/vi/jT1rg3TBf-I/0.jpg)](https://youtu.be/jT1rg3TBf-I "Claude Subagents vs Agent Teams: What's the difference? — Shaw Talebi")

## The delegation ladder

```mermaid
flowchart LR
    S[Script or<br/>single LLM call] --> A[One agent]
    A --> L[Agent loop]
    L --> SA[Sub-agents]
    SA --> SW[Swarm / team]
```

Climb one rung only when the rung below fails for a reason the next rung fixes.

| Rung | Shape | Use when | New problem you must solve |
|---|---|---|---|
| **0. Script / single call** | Deterministic code or one prompt | The steps are known | None. Cheapest and most reliable |
| **1. One agent** | Agent + tools until done | Steps are unknown but the task fits one context | Writing a clear brief and a check |
| **2. Agent loop** | Same agent restarted with fresh context | Many small tasks, or work that can improve against a metric | State on disk, stop rules, overfitting to the check |
| **3. Sub-agents** | A parent sends bounded tasks to workers that report back | Work splits into independent, read-heavy parts, or one context is too small | Handoff contracts, merging, a bad worker |
| **4. Swarm / team** | Peers share a task board and message each other | Many independent tasks that need discussion or parallel ownership | Claims, conflicts, shared memory, trust |

## What each rung costs

Anthropic's multi-agent research system reported that agents use about **4×** the tokens of a chat, and multi-agent systems about **15×**. The same system beat a single agent by about 90% on their research evaluation, because the task was broad and parallel.

| Signal | Move |
|---|---|
| Parallel, independent parts | Up |
| Too much context for one window | Up |
| Every step needs the same context | Down |
| Many agents editing the same files | Down |
| No objective way to check or merge results | Down |
| Task value is low compared with token cost | Down |

## Two schools of thought

- **"Don't build multi-agents"** (Cognition, 2025): share full context, and remember that every action carries implicit decisions. Parallel workers that can't see each other's decisions produce results that conflict.
- **"Orchestrate many agents"** (Anthropic research system, Claude Code agent teams, Codex subagents, Gas Town): isolate context, run in parallel, keep state outside the model.

Both are right for different tasks. Sub-agents work best for **reading** (search, review, analysis). Swarms that **write** need strict ownership of files or tasks.

## Your role at each rung

| You do | So the agents can |
|---|---|
| Write the goal, definition of done and constraints | Work without asking you |
| Build the check (tests, metrics, rubric) | Know when they are wrong |
| Set budgets (turns, tokens, time, concurrency) | Stop safely |
| Own the final result | Be wrong without harm |

"The agent executes. You're responsible for the result."

### Try this

Take one real task, such as "summarize every open issue in a repo and tag duplicates". Run it three ways and record time, tokens and errors:

```text
1. One agent:      "Read all open issues, summarize each, flag duplicates."
2. Sub-agents:     "Split the issues into 4 batches. Use one subagent per batch
                    to summarize. Then compare summaries yourself to flag duplicates."
3. Agent team:     "Create a team of 3. Each takes a batch. Teammates must message
                    each other about possible duplicates before finishing."
```

Use the cheapest version that is correct.

## Checklist

- Can a script or one call do it? Then stop there.
- Is there a check that tells you when the work is wrong?
- Are the parts truly independent?
- Who owns the final answer?
- What is the token, time and concurrency budget?
- Did you compare the result with a single-agent baseline?

## References

- [How we built our multi-agent research system — Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Building effective agents — Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
- [Don't Build Multi-Agents — Cognition](https://cognition.ai/blog/dont-build-multi-agents)
- [Why Do Multi-Agent LLM Systems Fail? (MAST)](https://arxiv.org/abs/2503.13657)
- [Claude Code: agent teams](https://code.claude.com/docs/en/agent-teams)
- [Codex: subagents](https://developers.openai.com/codex/subagents)
