# Authentication, sessions and JWT: stop the phish, check the token

> **Most real break-ins are someone logging in as you. Use phishing-resistant sign-in for the accounts that matter, and check every token you accept.**

⏱ ~12 min read · ~20 min hands-on
🔗 needs: [Google OAuth 2.0](/2026-09/week-2/03-google-oauth/) · [CORS & Middleware](/2026-09/week-2/02-cors-middleware/)

## 1. Spot the phish

Phishing is a fake message that makes you log in or click. Check, in this order:

| Check | Red flag |
|---|---|
| **The real domain**: read the address from right to left, up to the first `/` | `iitm-support.login-verify.com` belongs to `login-verify.com`, **not** to iitm.ac.in. |
| **Urgency or threat** | "Your account will be closed in 2 hours." |
| **A request for a password, OTP or key** | No genuine service asks you to reply with these. |
| **An unexpected attachment or "fee"** | A mail about a "mandatory course" or "project fee" you never heard of. |

When unsure, **do not click**. Open the site yourself by typing the address, or ask on the official forum.

## 2. Use passkeys where you can

A **passkey** replaces your password with a cryptographic key stored on your device. It is tied to the website's domain, so a lookalike site **cannot** use it. [GitHub's docs](https://docs.github.com/en/authentication/authenticating-with-a-passkey/about-passkeys) say passkeys are much harder to phish than SMS or app codes.

| Method | Can a phishing site steal it? |
|---|---|
| Password alone | Yes |
| Password + SMS or app code | Yes: you can be tricked into typing the code on a fake site |
| **Passkey or hardware security key** | **No**: the browser refuses a wrong domain |

Do this today: turn on a passkey for **GitHub and your email** (email resets every other account), and use a password manager so every password is unique. One caution: if a site still lets you sign in with SMS, an attacker can use that weaker path. Remove phishable fallbacks on your most important accounts.

## 3. Cookies: three flags to know

When a server logs you in, it usually sets a session cookie. Look at it in Chrome DevTools → Application → Cookies, or with `curl -i`.

```http
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax
```

| Flag | What it does |
|---|---|
| `HttpOnly` | JavaScript cannot read the cookie, so an XSS bug cannot steal it. |
| `Secure` | Sent only over HTTPS. |
| `SameSite=Lax` | Not sent on most cross-site requests, which blunts CSRF (a fake site making your browser act). |

## 4. Tokens (JWT): decode is not verify

A JWT has three parts: header, payload and signature. **Anyone can decode the payload.** It is only Base64, not encrypted. What protects you is **verifying** the signature and the claims.

```python
import jwt  # pip install pyjwt

# DANGEROUS: reads the claims without checking the signature
claims = jwt.decode(token, options={"verify_signature": False})

# SAFE: checks signature, algorithm, expiry, audience and issuer
claims = jwt.decode(
    token,
    key,
    algorithms=["ES256"],               # name the algorithm yourself, never trust the header
    audience="my-api",
    issuer="https://login.example.com",
    options={"require": ["exp", "iat"]},
)
```

A short checklist for any token you accept:

1. **Verify the signature** with a key you trust, and fix the allowed algorithm yourself.
2. **Check `exp`** (it has not expired), **`aud`** (it was meant for *your* service) and **`iss`** (the right issuer).
3. **Never put secrets in the payload.** It is readable by everyone.
4. Prefer **short lifetimes**. A stolen token then dies quickly.

### Try it (5 min)

Paste any JWT into [jwt.io](https://jwt.io) and read its payload. Change one character in the middle part and watch the signature fail. Then ask: what would my code do if it only **decoded** and never **verified**?

## 5. Brute force, rate limits and lockouts

A login form, a password-reset code or a one-time code is a guessing game unless the server limits guesses. The 2016 Facebook case in [Bug bounties](/2026-09/week-7/09-bug-bounty/) was exactly this: a six-digit code with no limit on guesses.

| Control | Why |
|---|---|
| **Limit attempts** per account **and** per IP, with a growing delay | Stops guessing without letting one attacker lock out everyone |
| **Short-lived codes**, single use | A guessed code expires before it can be found |
| **Same message** for "no such user" and "wrong password" | Does not reveal which accounts exist |
| **Alerts** on bursts of failures | You find out while it is happening (see A09) |

## 6. OAuth: common mistakes

You built a Google login in [Google OAuth 2.0](/2026-09/week-2/03-google-oauth/). The usual implementation errors are:

- **A loose `redirect_uri`.** Register exact redirect URLs. A pattern or wildcard can send the authorisation code to the wrong place.
- **No `state` check.** The `state` value ties the response to the request your user started. Without it, an attacker can complete someone else's login flow in your user's browser.
- **Trusting the ID token without verifying it.** Check the signature, `aud`, `iss` and `exp` as in section 4.
- **Using the access token as proof of identity.** An access token says what an app may do, not who the user is. Use the verified ID token.
- **Over-broad scopes.** Ask for the least you need.

## 7. Test your token checks

```python
import base64
import json
import time

import jwt
import pytest

KEY = "k" * 32


def b64(d):
    return base64.urlsafe_b64encode(json.dumps(d).encode()).rstrip(b"=").decode()


def verify(token):
    return jwt.decode(token, KEY, algorithms=["HS256"], audience="my-api", options={"require": ["exp"]})


def test_token_that_claims_no_signature_is_rejected():
    unsigned = b64({"alg": "none", "typ": "JWT"}) + "." + b64({"sub": "admin", "aud": "my-api", "exp": int(time.time()) + 60}) + "."
    with pytest.raises(jwt.PyJWTError):
        verify(unsigned)


def test_expired_token_is_rejected():
    old = jwt.encode({"sub": "a", "aud": "my-api", "exp": int(time.time()) - 5}, KEY, algorithm="HS256")
    with pytest.raises(jwt.ExpiredSignatureError):
        verify(old)


def test_wrong_audience_is_rejected():
    tok = jwt.encode({"sub": "a", "aud": "other", "exp": int(time.time()) + 60}, KEY, algorithm="HS256")
    with pytest.raises(jwt.InvalidAudienceError):
        verify(tok)


def test_good_token_passes():
    tok = jwt.encode({"sub": "a", "aud": "my-api", "exp": int(time.time()) + 60}, KEY, algorithm="HS256")
    assert verify(tok)["sub"] == "a"
```

I ran these four tests: all pass. They pin the three failures that matter most, because **you fixed the algorithm list yourself** instead of trusting the token's header. Juice Shop has JWT challenges (*Unsigned JWT*, *Forged Signed JWT*). On the Score Board, read their hints to see what a server that trusts the header looks like.

## Check your own project

```text
Which accounts have a passkey or hardware key?       Is my email one of them?
Does my login cookie have HttpOnly + Secure + SameSite?
Do I verify signature + exp + aud + iss on every token?
```
