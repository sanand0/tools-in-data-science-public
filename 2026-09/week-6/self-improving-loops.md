# Self-Improving Loops

> A **self-improving loop** lets an agent try a change, measure it against a fixed metric, keep it if it helps and undo it if it doesn't, over and over.

Andrej Karpathy's **autoresearch** (March 2026) made this pattern popular. An agent edits one training script, trains for 5 minutes, checks validation loss, and keeps or reverts the change. About 100 experiments run overnight.

## Short video

[![AutoResearch explained.. — Caleb Writes Code (5 min, April 2026)](https://img.youtube.com/vi/5-ekc3eXNvs/0.jpg)](https://youtu.be/5-ekc3eXNvs "AutoResearch explained.. — Caleb Writes Code")

## The ratchet

```mermaid
flowchart LR
    I[Idea] --> E[Edit the one allowed file]
    E --> C[git commit]
    C --> R[Run with a fixed budget]
    R --> M{Metric better?}
    M -->|Yes| K[Keep commit]
    M -->|No or crash| U[git reset]
    K --> L[Log result]
    U --> L
    L --> I
```

The branch only moves forward when the metric improves, like a ratchet.

## Four parts that make it work

| Part | autoresearch example | Your version |
|---|---|---|
| **One editable thing** | `train.py` only | A prompt, a config, a SQL query, one function |
| **A fixed, protected evaluator** | `prepare.py` and `evaluate_bpb` are read-only | A test set and scorer the agent can't edit |
| **A fixed budget per try** | 5 minutes of training | Same time, tokens or sample size for every try |
| **A log** | `results.tsv`: commit, metric, status, description | One row per try, including failures |

The human edits **`program.md`**, the instructions for the "research org". The agent edits the code.

## The `program.md` pattern

```markdown
Goal: get the lowest error on the dev set by changing only prompt.txt.

You CAN: edit prompt.txt.
You CANNOT: edit eval.py, the data, or install packages.

Loop forever:
1. Make one change to prompt.txt. git commit.
2. Run `uv run eval.py > run.log 2>&1`.
3. Read the score: `grep '^score:' run.log`.
4. Append to results.tsv: commit, score, keep|discard|crash, description.
5. If the score improved, keep the commit. Otherwise `git reset --hard HEAD~1`.

Simplicity rule: a tiny gain that adds a lot of complexity is not worth it.
Deleting something for an equal score is a win.
```

## The big trap: overfitting the check (Goodhart's law)

"When a measure becomes a target, it ceases to be a good measure." After hundreds of tries, the loop learns the **dev set**, not the task.

| Guard | How |
|---|---|
| **Held-out test set** | Score on dev during the loop. Check the final result once on a test set the agent never sees |
| **Protect the evaluator** | Read-only files, separate process, or a remote scoring API |
| **Watch for cheating** | Hard-coded answers, edited tests, a skipped eval. Read the diffs of the kept commits |
| **Prefer simplicity** | Penalize complexity, so gains come from ideas rather than patches |
| **Limit tries** | More tries means more chance of a lucky score. Re-run the top results |

## Beyond code: prompt optimizers

The same idea is built into tools:

- **DSPy GEPA** evolves prompts by reflecting on failures in natural language, scoring each version on a metric.
- **Eval-driven development**: write the evals first, then let an agent loop on the prompt or code until they pass.
- **Agent skills**: an agent updates its own `AGENTS.md` or skill file with lessons after each run. Review these updates like code.

### Try this: improve a classifier prompt overnight

```bash
mkdir prompt-lab && cd prompt-lab && git init
# prompt.txt     - the only file the agent may edit
# dev.jsonl      - 100 labelled examples (agent can read)
# test.jsonl     - 100 labelled examples (keep elsewhere; agent never sees it)
# eval.py        - prints "score: 0.83" on dev.jsonl
# program.md     - the loop instructions above
```

Start Claude Code or Codex in the folder, inside a sandbox, and say: *"Read program.md and start the loop."*

In the morning, plot `results.tsv`. Then score the best prompt **once** on `test.jsonl`. The gap between dev and test is how much the loop overfit.

## Checklist

- Is there exactly one thing the agent may change?
- Can the agent edit or bypass the evaluator? It must not.
- Is every try given the same budget?
- Is there a held-out set for the final check?
- Are you reading the diffs of the kept commits?

## References

- [karpathy/autoresearch](https://github.com/karpathy/autoresearch)
- [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning](https://arxiv.org/abs/2507.19457)
- [DSPy GEPA optimizer](https://dspy.ai/api/optimizers/GEPA/overview/)
- [Agent Evaluation & Benchmarking (Week 5)](../week-5/agent-evaluation-benchmarking.md)
