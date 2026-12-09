# Access control: IDOR, SSRF and CSRF

> **Broken access control is #1 on the OWASP list because it is easy to write and hard to see: the app works perfectly, for the wrong person.**

⏱ ~25 min read · ~2 hours hands-on ([Lab 1](/2026-09/labs/week-7/01-web-bugs-juice-shop/))
🔗 needs: [OWASP Top 10 (2025)](/2026-09/week-7/02-owasp-top-10-2025/) · [FastAPI Fundamentals](/2026-09/week-2/01-fastapi/) · [CORS & Middleware](/2026-09/week-2/02-cors-middleware/)

> ⚖️ Only test your own Juice Shop. See the [rules of engagement](/2026-09/week-7/00-rules-of-engagement/).

**Authentication** asks "who are you?". **Authorisation** (access control) asks "are you allowed to do *this* to *that* object?". Most serious bugs are the second question never being asked.

## IDOR: the missing ownership check

An **Insecure Direct Object Reference** happens when the app takes an identifier from the request (`/orders/1042`, `?user_id=7`) and returns or changes that object **without checking it belongs to the caller**.

```python
# VULNERABLE: checks you are logged in, never checks the note is yours
@app.get("/notes/{note_id}")
def read_note(note_id: int, authorization: str = Header()):
    current_user(authorization)
    return NOTES[note_id]
```

Why it is common: the login check works, the page works, and a test with one user passes. The bug only shows when a *second* user asks for the *first* user's object.

### Fix: authorise every object, every time

```python
@app.get("/notes/{note_id}")
def read_note(note_id: int, authorization: str = Header()):
    user = current_user(authorization)
    note = NOTES.get(note_id)
    if note is None or note["owner"] != user:   # same answer for "missing" and "not yours"
        raise HTTPException(404)
    return note
```

- Check on the **server**. Hiding a button in the page is not access control.
- Answer **404** for both "missing" and "not yours", so you do not confirm which ids exist.
- Do the check **in one shared place** (a dependency or middleware), so no endpoint can forget it.
- Unpredictable ids (UUIDs) slow guessing but are **not** a fix. They only hide the bug.
- The same rule covers *write* actions: reading is not the only thing to protect.

### Where to look in Juice Shop

On the Score Board, filter by **Broken Access Control**. Challenges such as *View Basket*, *Forged Feedback*, *Forged Review* and *Manipulate Basket* all come down to one question: which request carries an identifier or user field, and does the server verify it matches the caller? In your proxy, compare what the page sends with what you are allowed to change.

## Privilege escalation and "forced browsing"

| Pattern | Fix |
|---|---|
| A normal user can call an **admin** endpoint because only the menu is hidden | Check the role on the server for every admin route |
| A request field like `role` or `is_admin` is accepted from the client | Never copy client fields straight into a model. Allow-list the fields you accept ("mass assignment") |
| Sensitive routes rely on "nobody knows the URL" | Authenticate and authorise them like every other route |

## SSRF: making your server fetch things for an attacker

**Server-Side Request Forgery** happens when your server fetches a URL the user supplied (a link preview, an image import, a webhook). The request comes **from your server**, which can reach places the attacker cannot: internal services, `localhost`, and cloud metadata endpoints. OWASP 2025 counts SSRF under A01 for that reason.

```mermaid
flowchart LR
    A[Attacker] -->|url=http://internal-service| B[Your server]
    B -->|fetches| C[Internal network / metadata service]
    C -->|response| B
    B -->|returned or reflected| A
```

### Fix: allow-list first, then validate what the name resolves to

```python
import ipaddress
import socket
from urllib.parse import urlparse


def is_safe_url(url: str) -> bool:
    """Allow only public http(s) hosts. Resolve the name and reject private, loopback and link-local addresses."""
    parts = urlparse(url)
    if parts.scheme not in ("http", "https") or not parts.hostname:
        return False
    try:
        infos = socket.getaddrinfo(parts.hostname, parts.port or 443)
    except socket.gaierror:
        return False
    for info in infos:
        ip = ipaddress.ip_address(info[4][0])
        if ip.is_private or ip.is_loopback or ip.is_link_local or ip.is_reserved or ip.is_multicast:
            return False
    return True
```

Limits of this function, which you must understand:

- **It is a second line of defence.** The best fix is an **allow-list of the exact hosts** your feature needs.
- **Time-of-check versus time-of-use.** A hostname can resolve differently when you actually fetch it. Connect to the **address you validated**.
- **Redirects.** A safe URL can redirect to an unsafe one. Do not follow redirects blindly, or validate every hop.
- Run the fetcher with **no access to internal networks** and no cloud credentials.

## CSRF: the browser sends your cookie for you

**Cross-Site Request Forgery** works because browsers attach cookies automatically. If a logged-in user visits a hostile page, that page can make their browser send a request to your site, carrying their session cookie.

| Defence | How it helps |
|---|---|
| **`SameSite=Lax` or `Strict` cookies** | The browser stops sending the cookie on most cross-site requests. This is the main modern defence. |
| **CSRF tokens** | A secret value the page must send back, which a foreign site cannot read. |
| **Do not change state with `GET`** | Links and images are fetched by `GET` without asking. |
| **Check `Origin` / `Referer`** on state-changing requests | A cheap extra check. |
| **Bearer tokens in an `Authorization` header** | Not sent automatically, so not CSRF-prone (but they bring their own storage questions, see [Authentication](/2026-09/week-7/05-authentication-sessions-jwt/)). |

CORS and CSRF are different: CORS controls which sites can **read** responses from your API, while CSRF is about which sites can **cause** requests.

## Prove the fix stays

```python
from fastapi.testclient import TestClient

from ac_app import app, is_safe_url

client = TestClient(app)
ALICE = {"Authorization": "Bearer tok-alice"}


def test_user_reads_own_note():
    assert client.get("/notes/1", headers=ALICE).status_code == 200


def test_user_cannot_read_someone_elses_note():
    assert client.get("/notes/2", headers=ALICE).status_code == 404


def test_unknown_token_is_rejected():
    assert client.get("/notes/1", headers={"Authorization": "Bearer nope"}).status_code == 401


def test_internal_addresses_are_refused():
    for url in ["http://127.0.0.1/", "http://localhost/", "http://10.0.0.5/", "file:///etc/passwd"]:
        assert not is_safe_url(url), url


def test_a_public_host_is_allowed():
    assert is_safe_url("https://example.com/")
```

I ran this test file against the app code on this page: all five pass. A good habit for access control: **write the test for the second user first**.

## Check your own project

```text
For every endpoint that takes an id: where is the ownership check?
Which routes are admin-only, and is the role checked on the server?
Does my server ever fetch a URL a user gave me? What stops it reaching internal addresses?
Which cookies carry SameSite? Which requests change state?
```

## Go deeper

- [OWASP: Authorization cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP: SSRF prevention cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP: CSRF prevention cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
