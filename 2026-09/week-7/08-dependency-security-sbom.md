# Dependency security and SBOMs: know what you ship

> **Most of your project is code you did not write. Attackers know that, and now go after the packages, the build and the AI that suggests them.**

⏱ ~12 min read · ~25 min hands-on
🔗 needs: [UV — Basics](/2026-09/week-1/02-uv-1-basics/) · [Git & GitHub](/2026-09/week-1/04-git-github/)

Supply chain failures are new at **#3** in the [OWASP Top 10:2025](/2026-09/week-7/02-owasp-top-10-2025/). You can be hacked without writing a single bug, just by installing the wrong package.

## A real case: the Shai-Hulud npm worm (September 2025)

[CyberArk reports](https://www.cyberark.com/resources/threat-research/sandworm-in-the-supply-chain-lessons-from-the-shai-hulud-npm-attack-on-developer-and-machine-identities) that on 16–17 September 2025 a self-spreading worm poisoned more than 180 npm packages in under 24 hours.

```mermaid
flowchart LR
    A[Attacker gets a maintainer's token] --> B[Publishes a poisoned version]
    B --> C[You run npm install]
    C --> D[Install script runs on your machine]
    D --> E[Steals your tokens and keys]
    E --> F[Uses them to poison YOUR packages]
    F --> B
```

Three lessons, all from the write-ups:

1. **Install scripts run code.** A plain `npm install` was enough.
2. **Long-lived tokens are what spread it.** Stolen tokens let the worm publish as its victims.
3. **CI is a target too.** A later wave went after build systems. See [GitHub's response](https://github.blog/security/supply-chain-security/strengthening-supply-chain-security-preparing-for-the-next-malware-campaign/).

## What to do: a short checklist

| Do this | How |
|---|---|
| **Commit your lockfile** and install from it | Python: `uv lock`, then `uv sync --locked`. Node: `npm ci`. |
| **Do not run install scripts** you have not reviewed | `npm ci --ignore-scripts` |
| **Scan dependencies for known vulnerabilities** | `uv export --format requirements-txt --no-hashes > req.txt && uvx pip-audit -r req.txt` |
| **Turn on Dependabot** | Repo → Settings → Code security → Dependabot alerts and security updates |
| **Never `curl ... \| bash`** a script you have not read | Download it, read it, then run it. |
| **Use short-lived credentials** for publishing | Trusted publishing (below) |

## Harden your GitHub Actions workflow

A workflow is code that runs with your secrets, so treat it that way.

```yaml
name: ci
on: [push, pull_request]        # NOT pull_request_target (see below)

permissions:
  contents: read                # least privilege for the built-in GITHUB_TOKEN

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      # Pin third-party actions to a full commit SHA, not a movable tag
      - uses: actions/checkout@<40-character-commit-sha>  # v4.x
      - run: uv sync --locked && uv run pytest
```

Find the SHA behind a tag:

```bash
git ls-remote https://github.com/actions/checkout 'refs/tags/v4*'
```

Why each line matters:

- **`permissions: contents: read`**: if the workflow is hijacked, the token can only read.
- **Pin to a full SHA**: tags can be moved. [GitHub's docs](https://docs.github.com/en/actions/reference/security/secure-use) say a full-length SHA is the only way to use an action as an immutable release.
- **Avoid `pull_request_target` with code from a fork**: that trigger runs with secrets. Combined with checking out an untrusted pull request, it exposes your repo.

### Trusted publishing: no stored tokens

PyPI, npm and other registries support **trusted publishing**: your workflow proves who it is with a short-lived OIDC token, so there is no long-lived password to steal. On PyPI you register the GitHub repo and workflow as a trusted publisher, then give the job `id-token: write` and use `pypa/gh-action-pypi-publish`.

## AI makes this worse: slopsquatting

LLMs sometimes suggest packages that **do not exist**. If an attacker registers that name first, your `pip install` fetches their code.

- A [large study](https://arxiv.org/html/2406.10279v3) of 16 code models found about 19.7% of suggested packages were hallucinated (at least 5.2% for commercial models and 21.7% for open-source). That figure came mainly from older models and direct "what should I install?" prompts.
- A [newer analysis of five frontier models](https://socket.dev/blog/slopsquatting-targets-across-frontier-llms) found rates of roughly 4.6–6.1%, and 53 names still free to register. It found no evidence that those names had been taken by attackers.
- Names repeat, so attackers can predict them.

### Try it: check a name before you install it (2 min)

```bash
for name in requests definitely-not-a-real-pkg-9f3a2; do
  code=$(curl -s -o /dev/null -w "%{http_code}" "https://pypi.org/pypi/$name/json")
  echo "$name -> HTTP $code"   # 200 = exists, 404 = does not exist
done
```

✅ A 404 means the AI invented it. A 200 only means the name exists, not that it is safe. Check the release date, the download count and the project links before you trust a new package.

## SBOMs and vulnerability scanning

A **Software Bill of Materials (SBOM)** is an ingredient list of your software: every package and its exact version. When a new vulnerability is announced, an SBOM lets you answer "are we affected?" in minutes. The common formats are **CycloneDX** and **SPDX**.

### Make one for a Python project

```bash
uv lock                                                   # resolves exact versions
uv export --format cyclonedx1.5 -o sbom.cdx.json          # writes a CycloneDX SBOM
```

I ran this on a one-dependency project and got a CycloneDX 1.5 file listing 5 components (the package and its dependencies).

### Check the SBOM against a vulnerability database

[OSV.dev](https://osv.dev/) is an open database of advisories. This script sends every component in the SBOM to OSV and prints the ones with known advisories:

```python
# osv_check.py
"""List components in a CycloneDX SBOM that have known vulnerabilities (OSV.dev)."""
import json
import sys
import urllib.request

sbom = json.load(open(sys.argv[1]))
components = [c for c in sbom["components"] if c.get("purl")]
queries = [{"package": {"purl": c["purl"]}} for c in components]
hits = []
for i in range(0, len(queries), 500):
    req = urllib.request.Request(
        "https://api.osv.dev/v1/querybatch",
        data=json.dumps({"queries": queries[i : i + 500]}).encode(),
        headers={"Content-Type": "application/json"},
    )
    results = json.load(urllib.request.urlopen(req, timeout=60))["results"]
    for comp, res in zip(components[i : i + 500], results):
        if res.get("vulns"):
            hits.append((comp["name"], comp["version"], [v["id"] for v in res["vulns"]]))
print(f"{len(components)} components checked, {len(hits)} with known vulnerabilities")
for name, version, ids in sorted(hits, key=lambda h: -len(h[2]))[:10]:
    print(f"{name}@{version}: {len(ids)} advisories, e.g. {ids[0]}")
```

```bash
python osv_check.py sbom.cdx.json
```

On my test project, pinning `requests==2.31.0` produced: `requests@2.31.0: 6 advisories`. Juice Shop ships its own `bom.json` (CycloneDX, 445 components). Scanning it on the day I tested found 30 components with known advisories, which is normal for a deliberately vulnerable app. **The results change daily** as advisories are published, so your numbers will differ.

### Reading the results without panic

- An advisory means "this version has a known problem", **not** "you are exploitable". Check whether you **call the vulnerable code**, and whether an attacker can reach it.
- **Prioritise** by severity, by whether a fix exists and by exposure (internet-facing code first).
- **Fix** by upgrading, then **re-lock and re-scan**. If no fix exists, remove the dependency, or add a compensating control and note it.
- Add `pip-audit` or this scan to CI, so a new advisory fails a build instead of waiting for someone to look.

### Lockfiles and pinning

A lockfile records exact versions **and hashes**. Installing from it (`uv sync --locked`, `npm ci`) gives everyone the same bytes, and a tampered package no longer matches. Commit the lockfile, and review changes to it in pull requests like code.

## Check your own project

```text
Is my lockfile committed?            Are my Actions pinned to SHAs?
Do my workflows have `permissions:`? Did I read the package an AI suggested?
Which of my tokens never expire?
```
