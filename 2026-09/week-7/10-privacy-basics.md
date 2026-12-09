# Privacy basics for data people

> **Data about real people is a responsibility, not just a CSV. Collect less, protect it, and know what the law now expects.**

⏱ ~10 min read · ~15 min hands-on
🔗 needs: [Data Formats](/2026-09/week-1/08-data-formats/) · [Secrets and leaks](/2026-09/week-7/07-secrets-management/)

> ⚖️ This is a learning summary, **not legal advice**. Read the official text before you rely on it.

## Personal data in plain words

**Personal data** is anything that can identify a person, alone or combined: name, email, phone, face, voice, location, roll number, device id. Recordings of a person count.

## India's DPDP law, in short

India's Digital Personal Data Protection (DPDP) Act, 2023 now has its rules. The [DPDP Rules, 2025](https://pib.gov.in/PressReleasePage.aspx?PRID=2190655) were notified in November 2025, with an **18-month phased rollout**. The ideas to know:

| Term | Meaning |
|---|---|
| **Data Principal** | The person the data is about (you, your users). |
| **Data Fiduciary** | Whoever decides why and how personal data is processed. If your project collects user data, **that can be you**. |
| **Consent** | Clear, specific permission, for a stated purpose. |
| **Reasonable security** | Safeguards such as encryption, masking or tokenisation. |
| **Breach notification** | A duty to report certain breaches. |
| **Data Protection Board** | The body that handles complaints and enforcement. |

Cross-border transfers are allowed, subject to conditions the government sets. Check the current rules before you send user data to a foreign service.

## Habits that follow from it

| Habit | In practice |
|---|---|
| **Collect only what you need** | Do you need the date of birth, or only "over 18"? |
| **Say why and for how long** | A one-line purpose and a retention period. |
| **Don't leave it lying around** | No real user data in public repos, screenshots, gists or notebooks. |
| **Think before you send it to an AI** | A prompt to a hosted model leaves your machine. Redact first. |
| **Recording people** | Tell them what is recorded, why, who can see it and when it is deleted. |
| **Log carefully** | Do not write emails, tokens or full requests into logs. |

## Try it: pseudonymise a column (10 min)

```python
import hashlib
import secrets

SALT = secrets.token_hex(16)  # keep this secret, and keep it OUT of the dataset


def pseudonym(email: str) -> str:
    return hashlib.sha256((SALT + email.lower()).encode()).hexdigest()[:12]


rows = ["asha@example.com", "ravi@example.com", "asha@example.com"]
print([pseudonym(e) for e in rows])  # the same person always gets the same id
```

✅ The same person keeps the same id, so you can still count and join. But **a pseudonym is not anonymous.** Anyone with the salt and a list of emails can re-create the ids. Treat pseudonymised data as personal data, and never publish the salt.

## Check your own project

```text
What personal data do I collect?         Do I need every field?
Where is it stored, and who can read it?  What do I tell the user, and when do I delete it?
Does it reach an AI provider, a log or a public repo?
```
