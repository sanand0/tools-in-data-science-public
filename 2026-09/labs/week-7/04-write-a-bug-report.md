# Lab 4: Write a bug report

> Find a bug on your own machine, rate its severity and write a report that a stranger could reproduce and fix.

⏱ ~2 hours
🔗 needs: [Bug bounties](/2026-09/week-7/09-bug-bounty/) · [Access control](/2026-09/week-7/04-access-control-idor-ssrf-csrf/)

> ⚖️ **Your own machine, your own accounts.** No real program is involved.

## The target

Use the notes API from the [access-control page](/2026-09/week-7/04-access-control-idor-ssrf-csrf/), but **in its vulnerable form** (one that checks login but not ownership). Run it on `127.0.0.1` with two users, Alice and Bob, each with a note.

Alternatively, use the Juice Shop challenge **View Basket** on your own instance.

## Part 1: Reproduce and gather minimum proof (30 min)

1. As Alice, show that you can read **Bob's** note (or basket). Capture one request and one response in your proxy.
2. Show what you **cannot** do (for example reading a note that does not exist).
3. Decide the **smallest proof** that shows the bug. Redact anything real.

## Part 2: Rate it (20 min)

Use the [CVSS calculator](https://www.first.org/cvss/calculator/3.1) for a base score. Fill in the vector and explain, in one line each, why you chose each metric (attack vector, privileges required, user interaction, confidentiality, integrity, availability).

Then answer: **would the rating change** if the notes held (a) public recipes or (b) medical data? Explain.

## Part 3: Write the report (50 min)

Use the template on the [bug-bounty page](/2026-09/week-7/09-bug-bounty/). It must include a title that states the weakness and the impact, a severity with a vector, numbered steps that another person can follow, the impact, minimal proof, a fix suggestion and a note on what you did **not** do.

## Part 4: Review a peer's report (20 min)

Swap reports with a classmate. Without asking them anything, try to follow their steps. Write back:

- Did the steps reproduce the bug? Where did you get stuck?
- Is the severity argued from impact?
- One thing to cut and one thing to add.

## What to submit

- Your final report
- Your CVSS vector and reasoning, and the answer to the (a) and (b) question
- Your review of a peer's report

## Grading rubric (reviewed by TAs)

| Criterion | Points |
|---|---|
| Reproducible steps | 30 |
| Impact argued, not asserted | 25 |
| Severity rating and reasoning | 20 |
| Minimal proof, redacted | 15 |
| Clear, polite, no overclaiming | 10 |

## Stretch

Write the fix and the regression test, and add them to the report as the suggested remediation.
