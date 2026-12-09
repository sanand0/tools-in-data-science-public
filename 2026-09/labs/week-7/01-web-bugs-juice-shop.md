# Lab 1: Web bugs on Juice Shop, then fix and test

> Find the bugs in a deliberately vulnerable shop, then fix the same classes in a small app and leave behind tests that keep them fixed.

⏱ ~4 hours
🔗 needs: [Rules of engagement](/2026-09/week-7/00-rules-of-engagement/) · [Lab setup](/2026-09/week-7/01-lab-setup/) · [Injection and XSS](/2026-09/week-7/03-injection-and-xss/) · [Access control](/2026-09/week-7/04-access-control-idor-ssrf-csrf/)

> ⚖️ **Only your own Juice Shop on your own machine.** Tick the acknowledgement on the [rules page](/2026-09/week-7/00-rules-of-engagement/) first.

Start Juice Shop as in the [setup page](/2026-09/week-7/01-lab-setup/), with **your personal `CTF_KEY`**.

## Part 1: Discover (2 hours)

Open the **Score Board** and use its filters. Solve at least the challenges in the table. Use the in-app hints and the [companion guide](https://pwning.owasp-juice.shop/) when you are stuck. Those are the project's own learning materials.

| Class | Challenges (names as on the Score Board) |
|---|---|
| Observability and misconfiguration (A02) | *Confidential Document*, *Exposed Metrics*, *Error Handling* |
| Injection (A05) | *Login Admin*, *Database Schema*, *User Credentials* |
| XSS (A05) | *DOM XSS*, *Reflected XSS* |
| Access control (A01) | *View Basket*, *Forged Feedback* |
| Authentication (A07) | *Password Strength* |
| Cryptography (A04) | *Weird Crypto* |

For **each** challenge, write down in two or three sentences:

1. Which **request** carried your input (method, path, the field)?
2. What did the **server** do wrong?
3. Which **OWASP category** is it?
4. How would you fix it **in code**?

Do not paste exploit strings into your write-up. Describe the mechanism in words.

Print your flags:

```bash
uv run --with "python-socketio[client]" --with websocket-client flags.py
```

## Part 2: Fix a vulnerable app (90 min)

Save this as `vuln_app.py`. It contains three classes of bug from Part 1. **Do not run it on a shared network.** Run it only on `127.0.0.1`.

```python
import sqlite3

from fastapi import FastAPI, HTTPException
from fastapi.responses import HTMLResponse

app = FastAPI()
db = sqlite3.connect(":memory:", check_same_thread=False)
db.execute("create table users(id integer primary key, email text, password text, is_admin int)")
db.execute("create table products(id integer primary key, name text, secret text)")
db.executemany("insert into users values (?,?,?,?)", [(1, "admin@shop.test", "s3cret!", 1), (2, "bob@shop.test", "hunter2", 0)])
db.executemany("insert into products values (?,?,?)", [(1, "apple juice", "x"), (2, "banana juice", "y")])


@app.post("/login")
def login(email: str, password: str):
    # VULNERABLE: string-built SQL
    row = db.execute(f"select id, email, is_admin from users where email='{email}' and password='{password}'").fetchone()
    if not row:
        raise HTTPException(401)
    return {"id": row[0], "email": row[1], "is_admin": row[2]}


@app.get("/search")
def search(q: str):
    rows = db.execute(f"select name from products where name like '%{q}%'").fetchall()
    return [r[0] for r in rows]


@app.get("/hello", response_class=HTMLResponse)
def hello(name: str):
    return f"<h1>Hello {name}</h1>"  # VULNERABLE: reflected XSS
```

1. Write `test_security.py` with the tests below. Run them against the vulnerable app and confirm that **three fail**:

```python
import importlib
import os

import pytest
from fastapi.testclient import TestClient

APP = os.environ.get("APP_MODULE", "fixed_app")
client = TestClient(importlib.import_module(APP).app)


def test_a_quote_in_the_email_is_just_data():
    # O'Brien is a legitimate name. It must be a plain wrong-login (401), not a database error.
    r = client.post("/login", params={"email": "o'brien@shop.test", "password": "x"})
    assert r.status_code == 401


def test_normal_login_still_works():
    r = client.post("/login", params={"email": "bob@shop.test", "password": "hunter2"})
    assert r.status_code == 200 and r.json()["email"] == "bob@shop.test"


def test_search_injection_does_not_dump_users():
    r = client.get("/search", params={"q": "zzz' union select email from users--"})
    assert "admin@shop.test" not in r.text


def test_reflected_xss_is_escaped():
    r = client.get("/hello", params={"name": "<b>hi</b>"})
    assert "<b>" not in r.text
```

```bash
APP_MODULE=vuln_app uv run --with pytest --with fastapi --with httpx pytest -q test_security.py
```

2. Copy it to `fixed_app.py` and fix the code until all four tests pass:

```bash
APP_MODULE=fixed_app uv run --with pytest --with fastapi --with httpx pytest -q test_security.py
```

3. Add **two tests of your own**: one for another input that must stay harmless, and one that proves normal use still works.

## Part 3: Access control and SSRF (30 min)

Take the notes API and `is_safe_url` from the [access-control page](/2026-09/week-7/04-access-control-idor-ssrf-csrf/). Write one **new** test for each of these, run it, and show it passes:

- A second user cannot **change** the first user's note (add a `PUT` endpoint with the ownership check).
- A URL that redirects must not be trusted. Explain in two sentences how you would handle redirects.

## What to submit

- Part 1 write-up (one entry per challenge) and the `flags.py` output
- `fixed_app.py` and your `test_security.py`, plus the output of both test runs
- Part 3 tests and your redirect explanation

## Grading

- **Auto-checked:** the flags for the Part 1 challenges (computed from your personal key), and your tests running against a hidden vulnerable and fixed pair.
- **Reviewed:** the Part 1 write-up. Flags show you ran the lab, and the write-up shows you understood it.

## Stretch

Fix a bug class you found in Part 1 that is **not** in the vulnerable app, and write the test that would have caught it.
