# Delegating to One Agent

> **Delegation** means handing an agent a goal, the context, the limits and a way to check the result, then letting it work without you.

Most failed agent runs are failed briefs. A good brief takes five minutes and saves an hour of retries.

## Short video

[![How I Delegate to AI Agents (you can copy it) — Ankita Kulkarni (15 min, November 2026)](https://img.youtube.com/vi/yd9FyANPi3s/0.jpg)](https://youtu.be/yd9FyANPi3s "How I Delegate to AI Agents (you can copy it) — Ankita Kulkarni")

## The delegation cycle

```mermaid
flowchart LR
    B[Write brief] --> R[Agent runs]
    R --> V[You verify with evidence]
    V -->|Wrong| F[Fix the brief or the check]
    F --> B
    V -->|Right| D[Done]
```

When a run fails, fix the **brief or the check** first, not just the output.

## Six parts of a brief

| Part | Question it answers | Example |
|---|---|---|
| **Goal** | What outcome do I want, and why? | "Find which product lost the most revenue last quarter, for a board slide." |
| **Done** | How will we both know it is finished? | "A CSV with product, Q3 and Q4 revenue, and the change. Totals match `sales.db`." |
| **Context** | What does it need that it can't guess? | File paths, data dictionary, previous decisions, who the reader is |
| **Constraints** | What must it not do? | "Read-only. Don't install packages. Don't email anyone." |
| **Budget** | When should it stop? | "Max 30 turns or 15 minutes. Stop and report if blocked." |
| **Evidence** | What proof should it return? | "Show the SQL you ran and the row counts." |

## A brief template

```markdown
## Goal
<outcome + why it matters + who reads it>

## Done when
- <checkable condition 1>
- <checkable condition 2>

## Context
- Files: <paths>
- Facts it can't guess: <...>

## Constraints
- <what not to touch / install / send>

## Budget
- Max <N> turns / <M> minutes. If blocked, stop and list what you need.

## Return
- Summary in <=5 bullets
- Evidence: commands run, outputs, sources quoted verbatim
- Guesses marked as ASSUMPTION
```

## Habits that work

- **Ask it to interview you first.** "Before starting, ask me up to 5 questions that would change your approach."
- **Ramble, then trim.** Dictate everything you know, then ask the agent to turn it into a brief for you to edit.
- **Plan before acting.** Use plan mode (Claude Code) or ask for a plan, then approve it.
- **Make guesses visible.** Ask it to mark assumptions so you check them first.
- **Ask for evidence, not confidence.** "Show the test output" beats "I verified it works".
- **Run it more than once.** One success can be luck. Aim for "correct 99 times out of 100".

### Run a brief headless and check it

Headless mode lets a script delegate and inspect the result:

```bash
# Claude Code: read-only tools, JSON result with cost
claude -p "$(cat brief.md)" \
  --allowedTools "Read,Grep,Bash(sqlite3 *)" \
  --output-format json > run.json
jq -r '.result, .total_cost_usd' run.json

# Codex: sandboxed, final message saved to a file
codex exec --sandbox workspace-write \
  --output-last-message result.md "$(cat brief.md)"
```

Both CLIs can return output that follows a JSON Schema (`--json-schema` for `claude -p`, `--output-schema` for `codex exec`). Use it when another program reads the result.

### Measure reliability, not one run

```bash
for i in $(seq 1 10); do
  claude -p "$(cat brief.md)" --output-format json | jq -r .result > out-$i.txt
  python check.py out-$i.txt && echo pass || echo fail
done | sort | uniq -c
```

If 7 of 10 pass, the brief is not done. Read the 3 failures and fix the brief or the check.

## Common brief failures

| Symptom | Likely cause | Fix |
|---|---|---|
| Agent solves a different problem | Goal unclear | State the outcome and the reader |
| Never stops, or stops too early | No definition of done | Add checkable done conditions |
| Confident but wrong | No evidence asked for | Require commands, outputs and quotes |
| Breaks something outside scope | No constraints | Restrict tools and paths |
| Different answer each run | Hidden choices | Pin the data, format and method |

## Checklist

- Could a new colleague do the task from this brief alone?
- Is "done" checkable by a script or a quick look?
- Are tools and permissions the minimum needed?
- Is there a stop rule?
- Did you run it several times?

## References

- [Claude Code: run Claude Code programmatically (headless)](https://code.claude.com/docs/en/headless)
- [Codex: non-interactive mode](https://developers.openai.com/codex/noninteractive)
- [Building effective agents — Anthropic](https://www.anthropic.com/engineering/building-effective-agents)
- [52 Ways I Specify and Verify Agents — S Anand](https://www.s-anand.net/blog/52-ways-i-specify-and-verify-agents/)
