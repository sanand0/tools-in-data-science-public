# Lab 3: Secrets and supply chain

> Leak a fake key and clean it up, encrypt a secrets file, and scan a project's dependencies for known vulnerabilities.

⏱ ~3 hours
🔗 needs: [Secrets management](/2026-09/week-7/07-secrets-management/) · [Dependency security and SBOMs](/2026-09/week-7/08-dependency-security-sbom/)

> ⚖️ Everything uses **fake** secrets in a throwaway repo on your machine.

## What you need

`git`, [`uv`](https://docs.astral.sh/uv/), [`gitleaks`](https://github.com/gitleaks/gitleaks#installing), `age` and `sops`.

## Part 1: Leak a fake key and clean it up (45 min)

```bash
mkdir leak-drill && cd leak-drill && git init
python3 - <<'PY' > .env
import secrets, string
chars = string.ascii_letters + string.digits
print("GITHUB_TOKEN=ghp_" + "".join(secrets.choice(chars) for _ in range(36)))
PY
git add .env && git commit -m "add config"
echo ".env" > .gitignore
git rm --cached .env && git add .gitignore && git commit -m "ignore env"
```

1. **Prove it is still there:** `git log --all -p -- .env`.
2. **Find it with a scanner:** `gitleaks git -v`. Record the rule name, the file and the commit. (On my test the rule was `github-pat`.)
3. **Playbook step 1.** For a real key you would revoke it now. Write one sentence: what you would revoke, where, and how you would check for misuse.
4. **Remove it from history:**

```bash
uvx --from git-filter-repo git-filter-repo --invert-paths --path .env --force
git log --all -p -- .env      # prints nothing
gitleaks git -v               # reports no leaks
```

5. **Prevent a repeat:** add the gitleaks pre-commit hook from the [secrets page](/2026-09/week-7/07-secrets-management/), try to commit another fake token, and confirm the hook blocks it.

## Part 2: Encrypt a secrets file (45 min)

Follow the `age` and `sops` flow on the [secrets page](/2026-09/week-7/07-secrets-management/):

1. Generate a key, encrypt a file with two fake secrets, delete the plain file.
2. Show that decrypting with the right key works and with a wrong key **fails**.
3. Run a small Python program through `sops exec-env` that prints only the **first 4 characters** of a secret.
4. Run `gitleaks dir .` on the folder and explain what it reports and why. Where must the private key live?

## Part 3: Scan dependencies (60 min)

1. Make a project that pins an **old** version of a library (use `requests==2.31.0`), run `uv lock`, then `uv export --format cyclonedx1.5 -o sbom.cdx.json`.
2. Run the `osv_check.py` script from the [dependency page](/2026-09/week-7/08-dependency-security-sbom/). Record each advisory ID it reports.
3. Pick one advisory, read it, and answer: what is the weakness, which version fixes it, and **would your project actually be exposed?** (Be honest: sometimes the answer is no.)
4. Upgrade the library, re-lock and re-scan. Show before and after counts.
5. Also scan Juice Shop's own `bom.json` from the release you downloaded, and report the number of components, the number with known advisories, and the three with the most advisories. Your numbers will differ from mine, because advisories change daily.

## Part 4: Harden a workflow (30 min)

Take the workflow in the dependency page. List **three changes** that make it safer (read-only token permissions, actions pinned to a commit SHA, no `pull_request_target` with untrusted code) and say which attack each blocks.

## What to submit

- Part 1: `gitleaks` output before and after, and your one-sentence rotation plan
- Part 2: the encrypted file, the decrypt and wrong-key outputs, and your answers
- Part 3: the SBOM, the scan outputs before and after, and your exposure answer
- Part 4: the three changes with the attack each blocks

## Grading

- **Auto-checked:** that your repo history contains no secrets (a hidden scan), and that your SBOM is valid CycloneDX with the expected components.
- **Reviewed:** the rotation plan and the exposure answer in Part 3.
