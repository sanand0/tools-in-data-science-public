# Injection and XSS: when input becomes code

> **Injection is one idea in many costumes: the program mixes your data into a command, and the interpreter cannot tell where the data ends. This page is about recognising it, fixing it and proving the fix stays.**

⏱ ~25 min read · ~2 hours hands-on ([Lab 1](/2026-09/labs/week-7/01-web-bugs-juice-shop/))
🔗 needs: [Lab setup](/2026-09/week-7/01-lab-setup/) · [SQLite](/2026-09/week-1/05-sqlite/) · [OWASP Top 10 (2025)](/2026-09/week-7/02-owasp-top-10-2025/)

> ⚖️ Only test your own Juice Shop. See the [rules of engagement](/2026-09/week-7/00-rules-of-engagement/).

## The idea

A program builds a command (SQL, a shell line, an HTML page) by pasting user input into a string. If the input can contain the command's own syntax, the user can change what the command does.

```mermaid
flowchart LR
    A[User input] --> B[String concatenation]
    B --> C[SQL / shell / HTML interpreter]
    C --> D[Input is run as CODE]
    A --> E[Parameterised query / escaping]
    E --> F[Input stays DATA]
```

The fix is always the same shape: **keep data and command apart**, so the interpreter never sees the data as syntax.

| Where input lands | Vulnerable pattern | Fix |
|---|---|---|
| SQL | Building the query with an f-string or `+` | **Parameterised queries** (`?` placeholders) |
| HTML | Putting input straight into a page | **Escape on output**, plus a Content-Security-Policy |
| Shell | Passing input to a shell string | Pass an argument **list**, never `shell=True` |

### Finding it in Juice Shop

Juice Shop is built for self-directed discovery, so use its own materials rather than a recipe from this page:

- Open the **Score Board** and filter by the **Injection** and **XSS** categories.
- Each challenge has a hint and a "coding challenge" that shows the vulnerable code and asks you to choose the fix. Do those.
- The official [companion guide](https://pwning.owasp-juice.shop/) explains the techniques in depth.
- In your proxy, watch which request carries your input, and what the response does when the input contains a quote or an angle bracket. An error message or an unescaped echo is the signal.

Do the **Login Admin**, **Database Schema**, **User Credentials**, **DOM XSS** and **Reflected XSS** challenges. Note, for each one, which request carried your input and what the server did wrong.

## Fixing SQL injection

```python
# VULNERABLE: the input is part of the SQL text
row = db.execute(f"select id from users where email='{email}' and password='{password}'").fetchone()

# FIXED: the input travels separately from the SQL text
row = db.execute("select id from users where email=? and password=?", (email, password)).fetchone()
```

The database receives the command and the values on separate channels. No value can change the command. Also:

- **Least privilege.** The web app's database account should not be able to read tables it does not need.
- **Do not show database errors** to users. Log them privately (see the A10 pattern on the [OWASP page](/2026-09/week-7/02-owasp-top-10-2025/)).
- An ORM helps, but raw-SQL escape hatches in an ORM bring the bug back.
- **Dynamic names** (a column or table chosen by the user) cannot be parameterised. Check them against an allow-list.

## Fixing XSS

Cross-site scripting happens when untrusted input reaches a page as HTML or JavaScript, so it runs in the **victim's** browser with the site's permissions.

| Type | Where the input goes |
|---|---|
| **Reflected** | Straight from the request into the response |
| **Stored** | Saved, then shown to other users later |
| **DOM-based** | Never touches the server: client-side JavaScript writes it into the page |

```python
from html import escape

# VULNERABLE
return f"<h1>Hello {name}</h1>"

# FIXED: special characters become harmless text
return f"<h1>Hello {escape(name)}</h1>"
```

Layers, from most to least important:

1. **Escape on output** for the context it lands in (HTML body, attribute, JavaScript, URL). Template engines such as Jinja2 do this by default. Turn auto-escaping off only with a reason.
2. **Avoid dangerous sinks** in front-end code: prefer `textContent` over `innerHTML`.
3. **Content-Security-Policy** (CSP): a response header that limits where scripts may come from. It is a safety net, not a substitute for escaping. Start with `Content-Security-Policy: default-src 'self'`.
4. **Cookie flags** (`HttpOnly`) so a script cannot read the session cookie. See [Authentication and sessions](/2026-09/week-7/05-authentication-sessions-jwt/).

## Prove the fix stays: a regression test

Here is a small app with both bugs, and a test file that fails on the vulnerable version and passes on the fixed one. I checked this pair: 3 of 4 tests fail on the vulnerable app and all 4 pass on the fixed one.

```python
# test_security.py
import importlib
import os

from fastapi.testclient import TestClient

APP = os.environ.get("APP_MODULE", "fixed_app")
client = TestClient(importlib.import_module(APP).app)


def test_a_quote_in_the_email_is_just_data():
    # O'Brien is a legitimate name. It must be a plain wrong login (401), not a database error.
    r = client.post("/login", params={"email": "o'brien@shop.test", "password": "x"})
    assert r.status_code == 401


def test_normal_login_still_works():
    r = client.post("/login", params={"email": "bob@shop.test", "password": "hunter2"})
    assert r.status_code == 200


def test_search_cannot_reach_other_tables():
    r = client.get("/search", params={"q": "zzz' union select email from users--"})
    assert "admin@shop.test" not in r.text


def test_html_is_escaped_on_output():
    r = client.get("/hello", params={"name": "<b>hi</b>"})
    assert "<b>" not in r.text
```

The point of the exercise: a test is **the proof that your fix works and the guard that stops someone removing it**. Keep the "normal input still works" test, because a fix that breaks real users gets reverted.

Both the vulnerable and the fixed app are in [Lab 1](/2026-09/labs/week-7/01-web-bugs-juice-shop/).

## Shell injection in one line

```python
import subprocess

subprocess.run(["convert", filename, "out.png"])        # SAFE: arguments are a list
subprocess.run(f"convert {filename} out.png", shell=True)  # VULNERABLE: the shell parses the filename
```

## Check your own project

```text
Where does user input become SQL, HTML, a file path or a shell command?
Is every one parameterised, escaped or passed as a list?
Do I have a test that fails if someone reintroduces the bug?
```

## Go deeper

- [OWASP: Injection prevention cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html)
- [OWASP: XSS prevention cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [Pwning OWASP Juice Shop](https://pwning.owasp-juice.shop/)
