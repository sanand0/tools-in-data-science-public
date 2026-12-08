# Long-horizon agents: why they lose the plot, and how to keep them on track

> **Agents are good at short tasks and fragile at long ones. The failures are rarely clever. They are forgotten constraints and skipped checks.**

⏱ ~10 min read · ~20 min hands-on
🔗 needs: [Tracing and evals](/2026-09/week-8/04-tracing-and-evals/)

## From short tasks to long workflows

Computer-use agents operate software through the screen and keyboard. The classic benchmark, OSWorld, tested short tasks, mostly in one application at a time, and agents now score above 80% on it, higher than the ~72% human baseline [reported with it](https://epoch.ai/blog/osworld). So researchers built a harder one.

[OSWorld 2.0](https://huggingface.co/papers/2606.29537) uses 108 **long-horizon, real-world workflows**. The authors report that at release even the strongest agent finished only about **one in five** of them. Epoch AI has also cautioned that high scores on the first benchmark may reflect good *terminal* use more than good *GUI* use.

The authors' diagnosis is the useful part. Agents mainly fail by:

| Failure | What it looks like |
|---|---|
| **Losing track of constraints** | Step 3 breaks a rule stated in the first message. |
| **Missing mid-task information** | A new fact appears on step 7 and is not used. |
| **Skipping verification** | The agent says "done" without checking. |

Not by clicking the wrong button.

## Five habits that help

```mermaid
flowchart LR
    A[1 Write constraints to a file] --> B[2 Plan in checkpoints]
    B --> C[3 Verify every checkpoint with code]
    C --> D[4 Keep a log the agent can reread]
    D --> E[5 Human gate on risky steps]
```

1. **Write the constraints down once, in a file.** Keep a `constraints.md` the agent rereads at every checkpoint, instead of trusting a long chat history.
2. **Plan in checkpoints.** Each has an input, an output and a "done" test.
3. **Verify with code, not with the model's say-so.** A script that checks the output file exists and parses is worth more than "I have completed the task".
4. **Keep a progress log.** After each step the agent appends what it did and what it learned. The next step starts by reading it.
5. **Put a human gate in front of anything outbound or irreversible.** See [Prompt injection](/2026-09/week-8/01-prompt-injection-and-lethal-trifecta/).

## Try it: design a harness for one long task (20 min)

Pick a task that takes you about an hour, such as "collect 30 course pages, convert them to Markdown and build a search index". Write:

```text
constraints.md   (5 rules the agent must never break)
plan.md          (4 checkpoints, each with a one-line "done" test)
verify.sh        (a script that checks each "done" test and prints PASS or FAIL)
```

✅ Then ask: which checkpoint is most likely to fail silently, and does `verify.sh` catch it?

## Check your own project

```text
Where are my agent's rules written, and does it reread them?
What proves a step really finished?
Which step could do damage if it went wrong, and who approves it?
```

## Go deeper

- [OSWorld 2.0 paper summary](https://huggingface.co/papers/2606.29537)
- [Epoch AI on OSWorld](https://epoch.ai/blog/osworld)
