# Week 7: Security, from the web up

> **How software gets broken, and how to fix it, test the fix and report it. Practised on safe targets, in a sandbox, with the rules of engagement first.**

This is a practitioner week. For each topic you will **understand the mechanism, break it on a safe target, fix it in code and write the test that keeps it fixed**. Week 8 then applies the same thinking to AI agents.

> ⚖️ Start with the [rules of engagement](00-rules-of-engagement.md). Everything offensive happens only on targets you own or that the course provides.

## Read in this order

| # | Page | You will be able to |
|---|---|---|
| 0 | [Rules of engagement](00-rules-of-engagement.md) | Say what you may and may not test, and how to report a real finding. |
| 1 | [Lab setup](01-lab-setup.md) | Run Juice Shop, an intercepting proxy and your personal CTF key. |
| 2 | [OWASP Top 10 (2025)](02-owasp-top-10-2025.md) | Name the ten risks and map each to a page and a lab. |
| 3 | [Injection and XSS](03-injection-and-xss.md) | Recognise injection, fix it with parameters and escaping, and test the fix. |
| 4 | [Access control: IDOR, SSRF, CSRF](04-access-control-idor-ssrf-csrf.md) | Add ownership checks, guard server-side fetches and defend against CSRF. |
| 5 | [Authentication, sessions and JWT](05-authentication-sessions-jwt.md) | Verify tokens properly, set cookie flags, limit guessing and avoid common OAuth mistakes. |
| 6 | [Cryptography and TLS](06-cryptography-and-tls.md) | Choose the right primitive, store passwords safely and read TLS failures. |
| 7 | [Secrets management](07-secrets-management.md) | Scan, rotate and encrypt secrets, including a `sops` and `age` workflow. |
| 8 | [Dependency security and SBOMs](08-dependency-security-sbom.md) | Generate an SBOM, scan it against OSV and harden a CI workflow. |
| 9 | [Bug bounties](09-bug-bounty.md) | Read five real write-ups, rate severity and write a report that gets fixed. |
| 10 | [Privacy basics](10-privacy-basics.md) | Describe what India's DPDP rules ask of a developer. |

## Labs

| Lab | Time | What you do |
|---|---|---|
| [Lab 1: Web bugs on Juice Shop](../labs/week-7/01-web-bugs-juice-shop.md) | ~4 h | Solve challenges, then fix and test a vulnerable app. |
| [Lab 2: Authentication and cryptography](../labs/week-7/02-auth-and-crypto.md) | ~3 h | Test token checks, upgrade weak password hashes, read TLS failures. |
| [Lab 3: Secrets and supply chain](../labs/week-7/03-secrets-and-supply-chain.md) | ~3 h | Clean up a leak, encrypt secrets, scan dependencies. |
| [Lab 4: Write a bug report](../labs/week-7/04-write-a-bug-report.md) | ~2 h | Reproduce, rate and report a bug. |

Plan on roughly 12 hours of labs. Labs 1 and 4 are the core. Labs 2 and 3 can be split across the weekend.

## How this is graded

Each lab has two parts: **auto-checked** items (flags computed from your personal Juice Shop key, hidden tests, a hidden repo scan) and a **written report** that a TA reads. Flags show you ran the lab. The report shows you understood it.

## Next

[Week 8](../week-8/README.md) covers AI and agent security (prompt injection and MCP) and then how to build, trace and test agents.
