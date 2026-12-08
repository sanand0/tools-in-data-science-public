# Secrets management: scan, rotate, encrypt

> **An API key in a public repo is found by bots in minutes. Learn to prevent leaks, and to clean up fast when one happens anyway.**

⏱ ~10 min read · ~30 min hands-on (see the [Week 8 Lab 1](/2026-09/labs/week-8/01-attack-a-vulnerable-agent/))
🔗 needs: [Config Management](/2026-09/week-2/05-config-management/) · [Git & GitHub](/2026-09/week-1/04-git-github/)

A **secret** is anything that proves who you are or lets you spend money: API keys, tokens, passwords, private keys, database URLs, cookies.

## Where secrets leak

| Place | Example |
|---|---|
| Git history | A key committed once, then "deleted" in the next commit. It is still in history. |
| Notebooks and screenshots | A key printed in a cell output, or visible in a screenshot you post. |
| Logs and error pages | A request logged with its `Authorization` header. |
| Docker images | `COPY .env` bakes the file into a layer anyone can pull. |
| Chat prompts | A key pasted into an AI chat. |
| **Agent files** | `.env`, MCP config and agent instruction files that a coding agent reads or copies. |

### Why agents raise the stakes

A coding agent reads your files and runs commands as you. Reports from 2026 say this already shows in the data. GitGuardian's State of Secrets Sprawl 2026 is [reported](https://www.docker.com/blog/coding-agent-horror-stories-the-29-million-secret-problem/) (by Docker, a secondary source) to have counted about 28.65 million new hardcoded secrets on public GitHub in 2025, up 34%. It also reports commits assisted by Claude Code leaking at 3.2%, against a 1.5% baseline for all public commits. Treat these as reported figures, not settled facts. The direction is what matters.

## The leaked-key playbook (do these in order)

```mermaid
flowchart LR
    A[1 Revoke or rotate NOW] --> B[2 Check usage logs]
    B --> C[3 Set a spend cap]
    C --> D[4 Remove it from history]
    D --> E[5 Add scanning so it cannot repeat]
```

1. **Revoke or rotate the key first.** Anything pushed to a public repo is already copied. Deleting the commit does **not** un-leak it. A revoked key is worthless.
2. **Check the provider's usage logs** for calls you did not make.
3. **Set a budget or spend cap** on the replacement key (see the AI Pipe or provider dashboard).
4. **Remove the secret from history**, so it does not keep alerting scanners. See the lab for the commands.
5. **Add scanning**, below.

## Prevention

### 1. Keep secrets out of code

```bash
echo ".env" >> .gitignore            # never commit the real file
cp .env .env.example                 # commit a safe copy with fake values
```

Read config from the environment, as in [Config Management](/2026-09/week-2/05-config-management/).

### 2. Scan before you push

- **GitHub secret scanning and push protection**: Repo → Settings → Code security. It can block a push that contains a known key format.
- **[gitleaks](https://github.com/gitleaks/gitleaks)** finds secrets in files and in git history. Add it as a pre-commit hook:

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.30.1   # example tag: use the latest release from the gitleaks releases page
    hooks:
      - id: gitleaks
```

### 3. Limit the damage when a key leaks anyway

| Habit | Why |
|---|---|
| One key per project | Revoking one key does not break everything. |
| **Least privilege** (read-only, one resource) | A stolen key can do little. |
| **Short expiry** where possible | A leaked key dies by itself. |
| A **spend cap** on every AI key | The worst case is a known amount. |

### 4. With coding agents

- Keep real secrets **out of the project folder** the agent can read. Use a secrets manager or a shell variable set outside the project.
- Never paste a key into a prompt. Ask the agent to **read it from an environment variable** instead.
- Give agents **separate, scoped, capped keys**, not your personal one.
- Read the diff before you commit. Agents have been reported to commit `.env` files and even to remove the rule that ignores them.

## Vaults and encrypted secrets: a workflow you can run today

A `.env` file is fine on your laptop. For a team, you want secrets that are **encrypted at rest, auditable and rotatable**. Two tools make a good first step:

- [`age`](https://github.com/FiloSottile/age) generates simple encryption keys.
- [`sops`](https://github.com/getsops/sops) encrypts the **values** in a YAML or JSON file, so you can commit the file and still see which keys exist.

```bash
age-keygen -o key.txt                       # prints your PUBLIC key; keep key.txt OUT of the repo
printf 'OPENAI_API_KEY: sk-fake-1234567890\nDB_PASSWORD: hunter2\n' > secrets.yaml
sops encrypt --age <your-public-key> secrets.yaml > secrets.enc.yaml
rm secrets.yaml                             # delete the plain file
git add secrets.enc.yaml                    # safe to commit

export SOPS_AGE_KEY_FILE=key.txt            # only people with this file can decrypt
sops decrypt secrets.enc.yaml               # prints the values
sops exec-env secrets.enc.yaml 'python app.py'   # runs your app with the values as environment variables
```

I ran this flow with `age` 1.4 and `sops` 3.13: encrypt, decrypt and `exec-env` all worked, and decrypting with a wrong or empty key file failed with "Failed to get the data key". The encrypted file shows the key names and encrypted values:

```yaml
OPENAI_API_KEY: ENC[AES256_GCM,data:...,iv:...,tag:...,type:str]
```

Points to understand:

- **The private key is the new secret.** `key.txt` must not be committed. In my test, gitleaks flagged the folder that held it. I did not check which file matched, so keep the key file outside your repo.
- **Rotation:** to revoke someone, re-encrypt the file to a new key set and **rotate the underlying secrets**, because old copies of the file in Git history can still be decrypted with the old key.
- **Cloud vaults** (AWS Secrets Manager, Google Secret Manager, HashiCorp Vault) add central access control, audit logs and automatic rotation. They solve the same problem at larger scale. The habit to learn is the same: **the secret is fetched at run time and never stored in the code.**

## Rotation and revoking in practice

| Secret | Where to revoke |
|---|---|
| GitHub personal access token | GitHub, Settings, Developer settings, Tokens |
| Cloud or AI provider key | The provider's key page. Create the new key first, switch, then delete the old one. |
| Database password | Change it in the database, then update every service that uses it |
| A signing key | Publish the new key, then retire the old one after a grace period |

Practise the whole loop in [Lab 3](/2026-09/labs/week-7/03-secrets-and-supply-chain/).

## Check your own project

```text
Is .env in .gitignore, and was it ever committed?   Run: git log --all -p -- .env
Do my keys have a spend cap and an expiry?
Does my agent see a real key, or a scoped throwaway?
```
