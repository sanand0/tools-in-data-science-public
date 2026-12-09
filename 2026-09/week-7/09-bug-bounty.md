# Bug bounties: how simple bugs become serious reports

> **A bug bounty pays for impact, not for cleverness. Many of the best-known payouts came from a simple missing check, found by someone who looked carefully and then wrote it up clearly.**

⏱ ~30 min read · ~1.5 hours for the report exercise ([Lab 4](/2026-09/labs/week-7/04-write-a-bug-report/))
🔗 needs: [Rules of engagement](/2026-09/week-7/00-rules-of-engagement/) · [Access control](/2026-09/week-7/04-access-control-idor-ssrf-csrf/) · [Authentication](/2026-09/week-7/05-authentication-sessions-jwt/)

> ⚖️ You may test a program **only** within its published scope and rules. Read the policy first, every time.

## How a program works

```mermaid
flowchart LR
    A[Company publishes a policy:<br/>scope, rules, rewards] --> B[You find a bug<br/>inside scope]
    B --> C[You submit a report]
    C --> D[Triage: reproduce,<br/>check duplicate, rate severity]
    D --> E[Fix + reward]
    E --> F[Disclosure, if allowed]
```

| Term | Meaning |
|---|---|
| **Scope** | The assets you may test (for example `*.example.com`) and, just as important, what is **out of scope**. |
| **Rules** | Banned techniques: usually DoS, social engineering, touching other users' data. |
| **Safe harbour** | A statement that the company will not take legal action if you follow the policy. Check that it exists. |
| **Severity** | How serious the bug is, often rated with **CVSS**. |
| **Duplicate** | Someone reported it first. Usually you get nothing, so speed and uniqueness matter. |
| **Informative / N/A** | The company agrees it is real but not worth a reward, or does not consider it a vulnerability. |
| **Disclosure** | Whether, and when, you may publish. Most programs require permission. |

Platforms such as HackerOne, Bugcrowd and Intigriti host many programs. In India, [CERT-In](https://www.cert-in.org.in/RVDCP.jsp) runs a responsible-disclosure process for reporting vulnerabilities, and some organisations run their own programs.

## What decides the reward: impact

Programs rate by **what an attacker can do**, usually with the [CVSS](https://www.first.org/cvss/) score:

| CVSS score | Rating |
|---|---|
| 0.1 to 3.9 | Low |
| 4.0 to 6.9 | Medium |
| 7.0 to 8.9 | High |
| 9.0 to 10.0 | Critical |

The same weakness can be Low or Critical depending on **what it exposes and who can reach it**. Missing rate limiting on a "contact us" form is Low. The same missing limit on a code that resets any account is Critical. That is the core skill in this page: **show the impact, not just the flaw.**

## Five write-ups where a simple bug had a big effect

Read each one in full. I checked these facts against the sources named, and I note where sources disagree or a figure is not stated.

### 1. Facebook: a code you could guess (2016)

- **Bug:** The password-reset flow sends a six-digit code. On Facebook's `beta` hosts there was **no limit on guesses**, while the main site blocked after about 10 to 12 wrong attempts.
- **Why it mattered:** Guessing the code could let an attacker set a new password for an account that only needed a username to start the process.
- **Reward:** **$15,000**, reported by [Threatpost](https://threatpost.com/facebook-password-reset-bug-gave-hackers-access-to-any-account/116651) and [The Hacker News](https://thehackernews.com/2016/03/hack-facebook-account.html). Threatpost says Facebook gave it the amount.
- **Notes on the sources:** Dates differ slightly. The Hacker News says it was reported on 22 February 2016 and fixed the next day. Threatpost says it was fixed within hours. Threatpost quotes the researcher saying he only took over **his own** account while testing.
- **Lesson:** The flaw was not clever. It was a missing limit on a high-value endpoint, found by testing the *non-production* hosts as well as the main site. A **missing control + a powerful endpoint** is a serious bug.

### 2. Starbucks: a proxy that trusted the path (2020)

- **Bug:** A proxy endpoint passed a user-controlled path to an internal service. [Sam Curry's write-up](https://samcurry.net/hacking-starbucks/) says this reached an internal search service holding customer account data.
- **Scale:** The post says the service held nearly 100 million customer records.
- **Reward:** The post's timeline states **$4,000**.
- **Lesson:** Impact and reward are **not** linked in a simple way. A huge exposure paid a modest sum, because programs set their own scales. Do not treat a headline figure as typical.

### 3. Apple: many small findings (2020)

- A team of five researchers ran a three-month test and reported **55 issues**, **11 of them critical and 29 high** by their own assessment ([Sam Curry, Oct 2020](https://samcurry.net/hacking-apple/)). Reports at the time gave a total of **$288,500**. I could not read the exact wording of that line, so treat the figure as reported.
- Several of the issues were simple: a user-supplied value passed unchecked into a command, and an error message that leaked an internal credential.
- **Lesson:** Volume plus persistence matters. **Error messages are information.** Read every response closely.

### 4. Facebook via Dropbox: the check was only in the browser (2012)

- **Bug:** A filename with markup in it was **blocked in the web page** but could still arrive by syncing from a local folder. When shared to Facebook, the title was not escaped, giving stored XSS ([Detectify](https://blog.detectify.com/2012/12/30/how-i-hacked-facebook-and-received-a-3500-usd-facebook-bug-bounty/)).
- **Reward:** **$3,500** (from the post's title).
- **Lesson:** If a rule is enforced **only in the user interface**, another route to the same data skips it. Validation belongs on the server and on **output**.

### 5. A profile-edit IDOR (reported 2022, published 2024)

- **Bug:** A request that updates a profile accepted another account's identifier in its body. Changing it modified the other user's details. [HackerOne's write-up](https://www.hackerone.com/blog/how-idor-vulnerability-led-user-profile-modification) rates it **Critical** and names the target as an MTN Business site.
- **Reward:** **not stated** in the post. Do not assume a payout.
- **Lesson:** This is the [IDOR from the access-control page](/2026-09/week-7/04-access-control-idor-ssrf-csrf/): a missing ownership check on a *write*.

### What the five share

| Pattern | Seen in |
|---|---|
| A control exists in one place but not another (beta hosts, the UI, a side route) | 1, 4 |
| A powerful action reachable with a guessable or user-controlled value | 1, 2, 5 |
| An error or response that gives away more than it should | 3 |
| Impact is shown with a real, minimal proof, not by taking everything | all |

A caution that comes from practitioners, not from one source: a missing rate limit **on its own** is often closed as low value or informative. Its value comes from **what it protects**, as in the Facebook case.

## Choosing and reading a program

Before you test, read the policy and answer:

```text
What is in scope? What is explicitly out of scope?
Which techniques are banned?
Is there safe harbour?
How is severity decided, and what are the reward ranges?
How do I report, and may I disclose afterwards?
```

If you cannot answer all of these, **do not test**.

## Writing a report that gets fixed

A good report lets a stranger reproduce the problem in minutes. Use this structure:

```markdown
# <Weakness> in <feature> allows <impact>

**Severity:** High (CVSS 3.1: 8.1, vector: ...)   **Asset:** https://app.example/...

## Summary
Two sentences: what is wrong and what an attacker gains.

## Steps to reproduce
1. Create two test accounts, A and B.
2. As A, ... (request, with the exact URL and the one value you changed)
3. Observe: ...

## Impact
Who is affected, what data or action, how many users could be reached.

## Proof
Minimal evidence: one redacted request/response, a screenshot. Nothing more than needed.

## Fix suggestion
Check that the object belongs to the caller on the server.

## Notes
Tested only with my own accounts. No data was accessed beyond the minimum needed for proof.
```

Rules for the proof:

- **Use your own accounts** (two of them) to show cross-account bugs.
- **Take the minimum.** One record is proof. A thousand is a breach.
- **Redact** real personal data in screenshots.
- Be **polite and precise**. Do not threaten or hint at going public.
- Never say "critical" because it feels critical. **Argue the severity from the impact.**

Practise this in [Lab 4](/2026-09/labs/week-7/04-write-a-bug-report/).

## Habits of people who keep finding bugs

1. **Learn one class deeply** (for example access control) instead of every tool.
2. **Understand the app** like a user first. Know what each feature is *meant* to do, then test what happens when you break the assumption.
3. **Keep notes** of what you tested, so you do not repeat work or lose evidence.
4. **Test the edges**: older versions, mobile APIs, staging hosts, features that share an endpoint. All of that only **where scope allows**.
5. **Report fast, and report clearly.** Duplicates reward speed. Triage rewards clarity.

## Check your own thinking

```text
For a bug I might find: who can reach it, what is the worst realistic outcome, and can I prove it with my own test accounts?
Is it inside scope? Would the owner be comfortable with every step I took?
```

## Go deeper

- [FIRST: CVSS](https://www.first.org/cvss/)
- [HackerOne: how an IDOR led to profile modification](https://www.hackerone.com/blog/how-idor-vulnerability-led-user-profile-modification)
- [Sam Curry: Hacking Apple](https://samcurry.net/hacking-apple/) and [Hacking Starbucks](https://samcurry.net/hacking-starbucks/)
- [CERT-In: responsible vulnerability disclosure](https://www.cert-in.org.in/RVDCP.jsp)
