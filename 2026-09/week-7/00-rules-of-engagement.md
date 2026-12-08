# Rules of engagement: read this before any lab

> **This week teaches you to attack software so you can defend it. That is only legal and ethical when you stay inside the rules below.**

⏱ ~10 min read

> ⚖️ This page is a learning summary, **not legal advice**. If you are unsure whether something is allowed, **do not do it** and ask first.

## The one rule

**Attack only what you own, or what the course gives you to attack, or what a bug-bounty program has explicitly put in scope.** Everything else is off limits, even if it looks "obviously" vulnerable and even if your intentions are good.

## Where you may test

| Target | Allowed? |
|---|---|
| OWASP Juice Shop **running on your own machine** | Yes. It is built to be attacked. |
| The deliberately broken TLS test sites at `badssl.com` | Yes. They exist for exactly this. |
| Your own repos, your own projects, your own accounts | Yes. |
| A bug-bounty program, **only** the assets and techniques its policy lists | Yes, after you have read the policy (see [Bug bounties](/2026-09/week-7/09-bug-bounty/)). |
| IITM, the course platforms, Discourse, the exam site, other students' machines or apps | **No.** Never test these. |
| Any website, API or app you found but do not own and that has no published program | **No.** |

## What is never allowed, even inside a permitted target

- **Denial of service**: flooding, crashing or slowing a service for others.
- **Social engineering**: phishing, pretexting or tricking real people.
- **Touching other people's data.** If you find real personal data, stop, take the minimum evidence, and report it. Do not download more, do not share it, and do not "look around".
- **Persistence**: planting backdoors, accounts or scripts that stay behind.
- **Pivoting**: using one weakness to move into a different system you were not given.
- **Publishing details of an unfixed bug.**

## Why this is serious

Unauthorised access to a computer system can be a **civil wrong and a criminal offence** in India. Read the official text of the [Information Technology Act, 2000](https://www.indiacode.nic.in/) (start with **Section 43**, penalty and compensation for damage to a computer system, and **Section 66**, computer-related offences). "I was only testing" and "I told them afterwards" are not defences.

## If you find a real vulnerability

1. **Stop.** Do not try to see how far it goes.
2. **Write down** what you did, with timestamps, and keep only the minimum proof.
3. **Report it privately** to the owner. If there is no program, look for a `security.txt` or security contact on the site. In India, [CERT-In](https://www.cert-in.org.in/RVDCP.jsp) runs a responsible vulnerability disclosure and coordination process.
4. **Wait for a fix** and for permission before you say anything in public.

## Safe habits for the labs

- Run Juice Shop **only on a network you trust**. It is deliberately vulnerable and, run from the release archive, it listens on every network interface (see [Lab setup](/2026-09/week-7/01-lab-setup/)). Stop it when you finish.
- Use **fake** keys, fake accounts and fake data. Never put a real password or key into a lab app.
- Do not point a scanner (`ZAP`, `Burp`, `nmap`, `sqlmap`) at anything except the targets in the table above.
- Keep a short **log** of what you tested, when, and where. Bug-bounty programs expect it, and it protects you.

## Acknowledgement

Before you start each lab, confirm to yourself, and on the course page where one is provided:

```text
I will only test targets I own or that the course or a program has put in scope.
I will not harm other people's systems or data.
I will report anything I find responsibly and keep it private until it is fixed.
```
